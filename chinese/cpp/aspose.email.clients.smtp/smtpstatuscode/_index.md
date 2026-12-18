---
title: "SmtpStatusCode 枚举"
linktitle: "SmtpStatusCode"
articleTitle: "SmtpStatusCode"
second_title: "Aspose.Email for C++"
description: "SMTP 状态码"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.smtp/smtpstatuscode/
---

## SmtpStatusCode enumeration (32 values)

SMTP 状态码

| 值 | 描述 |
| --- | --- |
| NotDefined | 未定义 |
| GeneralFailure | 一般失败 |
| SystemStatus | 系统状态，或系统帮助回复。SMTP 状态 211 是一条提供邮件服务器状态详细信息的消息。在系统帮助回复的情况下，它是一条向用户请求帮助信息的消息。 |
| HelpMessage | 随后会出现供人类阅读的帮助信息。SMTP 214 通常作为对 “HELP” 命令的响应提供。用户通常会将其视为关于邮件服务器的信息显示，且它很可能以指向该邮件服务器上运行的特定 SMTP 软件的 FAQ 页面链接的形式出现。由于此错误的性质以及邮件服务器的响应方式，它通常被称为回复，例如 SMTP 回复 214。 |
| ServiceReady | SMTP 服务已就绪。 |
| ServiceClosingTransmissionChannel | 服务正在关闭传输通道 |
| AuthenticationSucceeded | 身份验证成功 |
| 成功 | 已执行并完成请求的操作。 |
| UserNotLocalWillForward | 收件人不在本服务器本地，但服务器会接受并转发该邮件。 |
| CannotVerifyUserWillAttemptDelivery | 无法对收件人进行 VRFY 验证，但服务器接受该邮件并尝试投递。 |
| Base64Response | 包含 [BASE64] 编码字符串的文本部分 |
| StartMailInput | 开始消息输入并以此结束。这表示服务器已准备好接受消息本身。 |
| ServiceNotAvailable | 服务不可用，连接将被关闭。 |
| PasswordTransitionNeeded | 需要进行密码迁移。 |
| MailboxBusy | 请求的命令失败，因为用户的邮箱不可用（例如已满）。请稍后再试。 |
| LocalErrorInProcessing | 该命令因服务器错误而中止。（在他们那边） |
| InsufficientStorage | 该命令因服务器系统存储不足而中止。 |
| ClientNotPermitted | 客户端没有权限。TLS 因临时原因不可用。请求的身份验证机制需要加密。 |
| CommandUnrecognized | 服务器因语法错误无法识别该命令。 |
| SyntaxError | 在命令参数中遇到语法错误。 |
| CommandNotImplemented | 此命令未实现。 |
| CommandNotPermitted | Сommand 在邮件事务期间不允许。 |
| UnrecognizedAuthenticationType | 未识别的身份验证类型 |
| AuthenticationRequired | SMTP 服务器需要安全连接或客户端未通过身份验证。但有时是收件人服务器将您的服务器列入黑名单，或电子邮件地址无效。 |
| AuthenticationMechanismIsToWeak | 身份验证机制太弱 |
| CredentialsInvalid | 身份验证凭据无效 |
| EncryptionRequiredRequestedMechanism | 请求的身份验证机制需要加密 |
| MailboxUnavailable | 它通常表示远程端的电子邮件地址不存在。 |
| UserNotLocalTryAlternatePath | "User not local or invalid address – Relay denied". 意味着，如果您的地址和收件人的地址都未在服务器本地托管，转发可能会被中断。 |
| ExceededStorageAllocation | "Requested mail actions aborted – Exceeded storage allocation": 简单来说，收件人的邮箱已超出其限制。 |
| MailboxNameNotAllowed | "Requested action not taken – Mailbox name invalid". 也就是说，收件人行中有一个不正确的电子邮件地址。 |
| TransactionFailed | 这意味着事务已失败。这是永久性错误，服务器不会再次尝试发送该消息。 |

