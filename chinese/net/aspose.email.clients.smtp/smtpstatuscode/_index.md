---
title: "枚举 SmtpStatusCode"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Smtp.SmtpStatusCode 枚举。SMTP 状态码"
type: docs
weight: 16000
url: /zh/net/aspose.email.clients.smtp/smtpstatuscode/
---
## SmtpStatusCode enumeration

SMTP 状态码

```csharp
public enum SmtpStatusCode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `0` | 未定义 |
| GeneralFailure | `-1` | 一般失败 |
| SystemStatus | `211` | 系统状态或系统帮助回复。SMTP 状态码 211 是一条提供邮件服务器状态详细信息的消息。在系统帮助回复的情况下，它是发送给用户请求帮助信息的消息。 |
| HelpMessage | `214` | 随后会出现供人类阅读的帮助信息。SMTP 214 通常作为对 “HELP” 命令的响应提供。用户通常会收到这条信息，显示有关邮件服务器的内容，且最可能以指向该邮件服务器上运行的特定 SMTP 软件 FAQ 页面 的链接形式出现。由于此错误的性质以及邮件服务器的响应方式，它通常被称为回复，例如 SMTP Reply 214。 |
| ServiceReady | `220` | SMTP 服务已就绪。 |
| ServiceClosingTransmissionChannel | `221` | 服务正在关闭传输通道 |
| AuthenticationSucceeded | `235` | 身份验证成功 |
| Ok | `250` | 已执行并完成请求的操作。 |
| UserNotLocalWillForward | `251` | 收件人不在本服务器上，但服务器会接受并转发该消息。 |
| CannotVerifyUserWillAttemptDelivery | `252` | 无法对收件人进行 VRFY 验证，但服务器接受该消息并尝试投递。 |
| Base64Response | `334` | 包含 [BASE64] 编码字符串的文本部分 |
| StartMailInput | `354` | 开始输入消息并以此结束。这表示服务器已准备好接受消息本身。 |
| ServiceNotAvailable | `421` | 服务不可用，连接将被关闭。 |
| PasswordTransitionNeeded | `432` | 需要进行密码转换 |
| MailboxBusy | `450` | 请求的命令失败，因为用户的邮箱不可用（例如已满）。请稍后再试。 |
| LocalErrorInProcessing | `451` | 该命令因服务器错误而被中止。（在他们那边） |
| InsufficientStorage | `452` | 该命令因服务器系统存储不足而被中止。 |
| ClientNotPermitted | `454` | 客户端没有权限。TLS 因临时原因不可用。请求的身份验证机制需要加密。 |
| CommandUnrecognized | `500` | 服务器由于语法错误无法识别该命令。 |
| SyntaxError | `501` | 在命令参数中遇到语法错误。 |
| CommandNotImplemented | `502` | 此命令未实现。 |
| CommandNotPermitted | `503` | Сommand 在邮件事务期间不被允许。 |
| UnrecognizedAuthenticationType | `504` | 未识别的身份验证类型 |
| AuthenticationRequired | `530` | SMTP 服务器要求安全连接或客户端未通过身份验证。但有时问题在于收件方服务器将您的服务器列入黑名单，或电子邮件地址无效。 |
| AuthenticationMechanismIsToWeak | `534` | 身份验证机制太弱。 |
| CredentialsInvalid | `535` | 身份验证凭据无效 |
| EncryptionRequiredRequestedMechanism | `538` | 请求的身份验证机制需要加密 |
| MailboxUnavailable | `550` | 它通常指示远程端的电子邮件地址不存在。 |
| UserNotLocalTryAlternatePath | `551` | "User not local or invalid address – Relay denied"。这意味着，如果您的地址和收件人的地址都未在服务器本地托管，则中继可能会被中断。 |
| ExceededStorageAllocation | `552` | "Requested mail actions aborted – Exceeded storage allocation"：简而言之，收件人的邮箱已超出其存储限制。 |
| MailboxNameNotAllowed | `553` | "Requested action not taken – Mailbox name invalid"。也就是说，收件人行中存在错误的电子邮件地址。 |
| TransactionFailed | `554` | 这意味着事务已失败。这是永久性错误，服务器不会再次尝试发送该消息。 |

### 另请参见

* namespace [Aspose.Email.Clients.Smtp](../../aspose.email.clients.smtp/)
* assembly [Aspose.Email](../../)


