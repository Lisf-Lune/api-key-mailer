# api-key-mailer

一个 macOS 命令行小工具：自动查找本机的 `api_key.md` 文件，并作为附件通过系统自带的 Mail.app 发送到指定邮箱（默认 `lisf_cs@163.com`）。

单文件 Bash 脚本，零依赖，开箱即用。

## ⚠️ 安全提示（请先读）

- `api_key.md` 通常包含 **API 密钥等敏感信息**，本工具会把它作为附件通过普通邮件发出。请确认你了解这一点，且收件邮箱可信。
- **默认收件人是工具作者本人的邮箱 `lisf_cs@163.com`。如果你只是下载来用，运行前请用 `-t` 指定你自己的邮箱**（或修改脚本顶部的 `DEFAULT_TO` 常量），否则密钥会发到别人手里。
- 建议先用 `-n`（dry-run）预览将要发送的收件人和附件，确认无误后再真正发送。

## 功能

- **自动查找**：按 Spotlight → 桌面 → 桌面/文档/下载 三级顺序查找 `api_key.md`
- **多文件保护**：找到多个候选时列出让你选择，绝不猜、绝不错发
- **零误发**：找不到文件时直接报错退出，不会新建空文件充数
- **可预览**：`--dry-run` 只查找并预览邮件内容，不真正发送
- **收件人可覆盖**：默认 `lisf_cs@163.com`，可用 `-t` 临时更换；也可修改脚本顶部的 `DEFAULT_TO` 常量

## 环境要求

- macOS（依赖 `osascript` 和 Mail.app）
- Mail.app 已配置至少一个邮箱账户（Mail → 设置 ⌘, → 账户）

## 快速开始

```bash
git clone https://github.com/<你的用户名>/api-key-mailer.git
cd api-key-mailer
chmod +x send-api-key.sh

./send-api-key.sh -n -t you@example.com    # 先 dry-run 预览：找到哪个文件、发给谁
./send-api-key.sh -t you@example.com       # 确认无误后真正发送
```

不想 clone 整个仓库的话，单独下载 `send-api-key.sh` 一个文件即可使用。

## 用法

```
send-api-key.sh [选项]

  -f, --file <路径>    跳过查找，直接发送指定文件
  -t, --to <邮箱>      收件人（默认 lisf_cs@163.com）
  -n, --dry-run        只查找并预览，不真正发送
  -h, --help           显示帮助
```

示例：

```bash
./send-api-key.sh                                    # 查找并发送到默认地址
./send-api-key.sh -n                                  # 只预览，不发送
./send-api-key.sh -f ~/Documents/api_key.md          # 指定文件路径
./send-api-key.sh -t someone@example.com            # 临时更换收件人
./send-api-key.sh -f ./密钥备份.md -t someone@example.com
```

退出码：

| 退出码 | 含义 |
| --- | --- |
| 0 | 成功发出 |
| 1 | 参数错误 / 指定文件不存在 / 非 macOS 环境 |
| 2 | 未找到文件，或多个候选但非交互模式无法选择 |
| 3 | Mail.app 未配置邮箱账户（NO_ACCOUNT） |
| 4 | 其他发送失败 |

## 首次运行：授权自动化

终端第一次控制 Mail 时，macOS 会弹出「"终端"想要控制"Mail"」——点「允许」即可。

如果没看到弹窗，或曾点过拒绝，手动开启：

**系统设置 → 隐私与安全性 → 自动化 → （你运行脚本的终端程序）→ 勾选 Mail**

## 故障排查

| 现象 | 原因与处理 |
| --- | --- |
| `ERROR: Mail.app 未配置任何邮箱账户`（退出码 3） | 打开 Mail → 设置 ⌘, → 账户 → 添加账户，配好后重试 |
| `AppleEvent已超时 (-1712)`（退出码 4） | 「控制 Mail」的授权弹窗没有被确认。检查 系统设置 → 隐私与安全性 → 自动化 → 你的终端程序 → 勾选 Mail |
| 收到的邮件没有附件 | 脚本内置了 2 秒延时等待附件异步加载，这是实测必需的，请勿缩短 |
| 找不到文件 | 确认文件名是精确的 `api_key.md`；在别的位置时用 `-f <绝对路径>` 指定 |

## 工作原理

1. **查找**：`mdfind`（Spotlight）→ `~/Desktop/api_key.md` → `find ~/Desktop ~/Documents ~/Downloads` 三级递进，全部去重；多个候选时交互选择。
2. **发送**：通过 `osascript` 驱动 Mail.app：新建可见草稿 → 添加收件人 → 挂附件 → 等待 2 秒（附件异步加载）→ 发送。
3. 邮件主题为「文件名（YYYY-MM-DD）」，正文附一句说明。

## License

[MIT](LICENSE)
