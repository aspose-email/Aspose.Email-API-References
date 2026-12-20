---
title: "SmtpStatusCode"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 130
url: /zh/python-net/aspose.email.clients.smtp/smtpstatuscode/
---

## SmtpStatusCode enumeration

Smtp 状态码

## Members
| 成员名称 | 描述 |
| :- | :- |
| NOT_DEFINED | 未定义 |
| GENERAL_FAILURE | 一般失败 |
| SYSTEM_STATUS | 系统状态，或系统帮助响应。<br/>            SMTP 状态 211 是一条提供邮件服务器状态详细信息的消息。<br/>            在系统帮助响应的情况下，它是一条向用户请求帮助信息的消息。 |
| HELP_MESSAGE | 帮助信息将随后提供给人类阅读者。 <br/>            SMTP 214 通常作为对 “HELP” 命令的响应提供。 <br/>            用户通常会将其视为关于邮件服务器的信息显示，且它很可能以指向运行在该邮件服务器上的特定 SMTP 软件的 FAQ 页面链接的形式出现。<br/>            由于此错误的性质以及邮件服务器的响应方式，通常将其称为回复，即 SMTP Reply 214。 |
| SERVICE_READY | SMTP 服务已就绪。 |
| SERVICE_CLOSING_TRANSMISSION_CHANNEL | 服务正在关闭传输通道 |
| AUTHENTICATION_SUCCEEDED | 身份验证成功 |
| 成功 | 已执行并完成请求的操作。 |
| USER_NOT_LOCAL_WILL_FORWARD | 收件人不在本服务器本地，但服务器将接受并转发该邮件。 |
| CANNOT_VERIFY_USER_WILL_ATTEMPT_DELIVERY | 无法对收件人进行 VRFY 验证，但服务器接受该邮件并尝试投递。 |
| BASE_64_RESPONSE | 包含 [BASE64] 编码字符串的文本部分 |
| START_MAIL_INPUT | 开始输入邮件内容并以此结束。这表示服务器已准备好接受邮件本身。 |
| SERVICE_NOT_AVAILABLE | 服务不可用，连接将被关闭。 |
| PASSWORD_TRANSITION_NEEDED | 需要进行密码转换 |
| MAILBOX_BUSY | 请求的命令失败，因为用户的邮箱不可用（例如已满）。请稍后再试。 |
| LOCAL_ERROR_IN_PROCESSING | 该命令因服务器错误而中止。（在他们那边） |
| INSUFFICIENT_STORAGE | 该命令因服务器系统存储不足而中止。 |
| CLIENT_NOT_PERMITTED | 客户端没有权限。<br/>            TLS 因临时原因不可用。 <br/>            请求的身份验证机制需要加密。 |
| COMMAND_UNRECOGNIZED | 服务器因语法错误无法识别该命令。 |
| SYNTAX_ERROR | 在命令参数中遇到语法错误。 |
| COMMAND_NOT_IMPLEMENTED | 此命令未实现。 |
| COMMAND_NOT_PERMITTED | 在邮件事务期间不允许执行该命令 |
| UNRECOGNIZED_AUTHENTICATION_TYPE | 未识别的身份验证类型 |
| AUTHENTICATION_REQUIRED | SMTP 服务器需要安全连接或客户端未通过身份验证。<br/>            但有时是因为收件方服务器将您的服务器列入黑名单，或电子邮件地址无效。 |
| AUTHENTICATION_MECHANISM_IS_TO_WEAK | 身份验证机制太弱 |
| CREDENTIALS_INVALID | 身份验证凭据无效 |
| ENCRYPTION_REQUIRED_REQUESTED_MECHANISM | 请求的身份验证机制需要加密 |
| MAILBOX_UNAVAILABLE | 这通常表示远程端的电子邮件地址不存在。 |
| USER_NOT_LOCAL_TRY_ALTERNATE_PATH | "User not local or invalid address – Relay denied". <br/>            意味着，如果您的地址和收件人的地址都未在服务器本地托管，转发可能会被中断。 |
| EXCEEDED_STORAGE_ALLOCATION | "Requested mail actions aborted – Exceeded storage allocation": 简单来说，收件人的邮箱已超出其配额。 |
| MAILBOX_NAME_NOT_ALLOWED | "Requested action not taken – Mailbox name invalid". <br/>            也就是说，收件人行中有一个不正确的电子邮件地址。 |
| TRANSACTION_FAILED | 这意味着事务已失败。 <br/>            这是一个永久性错误，服务器不会再次尝试发送该消息。 |

### 另请参阅

* namespace [aspose.email.clients.smtp](/email/python-net/aspose.email.clients.smtp/)
* assembly [Aspose.Email](/email/python-net/)

