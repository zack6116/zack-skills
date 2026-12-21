---
slug: zack-mail-send
displayName: QQ 邮箱发信
version: 1.0.0
license: MIT
summary: 用使用者自己的 QQ 邮箱 SMTP 授权码发送邮件。
name: mail-send
description: |
  发送邮件 - 使用QQ邮箱SMTP发送邮件

  Triggers when user mentions:
  - "发送邮件"
  - "send email"
  - "发个邮件"
---

# mail-send

使用QQ邮箱SMTP发送邮件。

## 配置要求

在 `~/.zshrc` 中配置以下环境变量：

```bash
export EMAIL_USER="你的QQ邮箱@qq.com"
export EMAIL_PASS="你的SMTP授权码"
```

## 使用方法

直接提供：
- 收件人邮箱
- 邮件标题
- 邮件正文

## 实现方式

1. 自动从 `~/.zshrc` 读取 `EMAIL_USER` 和 `EMAIL_PASS`
2. 使用 Python aiosmtplib 库发送邮件

## 注意事项

- 授权码不是邮箱密码，需要在QQ邮箱网页 → 设置 → 账户 → 开启SMTP服务 → 生成授权码
- 授权码格式：16位字符
- 需先安装 aiosmtplib（`pip install aiosmtplib==5.1.3`；固定版本）