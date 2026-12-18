---
title: "Aspose::Email::Clients::Smtp::SmtpClient 类"
linktitle: "SmtpClient"
articleTitle: "SmtpClient"
second_title: "Aspose.Email for C++"
description: "允许应用程序使用简单邮件传输协议 (SMTP) 发送消息。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.smtp/smtpclient/
---

## SmtpClient class

**Inherits:** Aspose::Email::Clients::EmailClient, Aspose::Email::Clients::Smtp::IMailTransferAgent

允许应用程序使用简单邮件传输协议 (SMTP) 发送消息。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SmtpClient (17 overloads)](./smtpclient/) | 初始化 SmtpClient 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [BeginForward (13 overloads)](./beginforward/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [BeginNoop (6 overloads)](./beginnoop/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [BeginSend (26 overloads)](./beginsend/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [BeginSendQueue (3 overloads)](./beginsendqueue/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [BeginValidateCredentials (6 overloads)](./beginvalidatecredentials/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [EndBeginSendQueue](./endbeginsendqueue/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [EndForward](./endforward/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [EndNoop](./endnoop/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [EndSend](./endsend/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [EndValidateCredentials](./endvalidatecredentials/) | 请注意：此方法仅用于版本早于 4.5 的 .NET 框架。 |
| [Forward (6 overloads)](./forward/) | 将指定的消息转发给收件人 |
| [get_AllowedAuthentication](./get_allowedauthentication/) | 获取用户允许的身份验证类型的枚举 |
| [get_DefaultPort](./get_defaultport/) | 获取客户端的默认端口 |
| [get_DeliveryMethod](./get_deliverymethod/) | 获取投递方式。 |
| [get_HelloMessage](./get_hellomessage/) | 获取 HELO/EHLO 字符串。 |
| [get_PickupDirectoryLocation](./get_pickupdirectorylocation/) | 获取应用程序保存邮件以供本地 SMTP 服务器处理的目录。请注意：仅允许使用绝对路径。 |
| [get_Pool](./get_pool/) | 获取客户端的连接池 |
| [get_SmtpQueueLocation](./get_smtpqueuelocation/) | 获取应用程序保存邮件以供在 SMTP 队列中发送处理的目录。请注意：仅允许使用绝对路径。 |
| [get_SupportedAuthentication](./get_supportedauthentication/) | 获取服务器支持的身份验证类型的枚举 |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/) | 获取一个 Boolean 值，用于控制是否在请求中发送 DefaultCredentials。 |
| [get_UseTnef](./get_usetnef/) | 获取一个 boolean 值，用于控制消息是否以 TNEF 格式发送。注意，当加载的消息包含 tnef 时，消息现在会以 TNEF 格式发送。 |
| [Noop (3 overloads)](./noop/) | “No operation” 命令 |
| [Send (10 overloads)](./send/) | 发送指定的消息。 |
| [SendToQueue](./sendtoqueue/) | 将消息追加到队列 |
| [set_AllowedAuthentication](./set_allowedauthentication/) | 设置用户允许的身份验证类型的枚举 |
| [set_DeliveryMethod](./set_deliverymethod/) | 设置投递方式。 |
| [set_HelloMessage](./set_hellomessage/) | 设置 HELO/EHLO 字符串。 |
| [set_PickupDirectoryLocation](./set_pickupdirectorylocation/) | 设置应用程序保存邮件以供本地 SMTP 服务器处理的目录。请注意：仅允许使用绝对路径。 |
| [set_SmtpQueueLocation](./set_smtpqueuelocation/) | 设置应用程序保存邮件以供在 SMTP 队列中发送处理的目录。请注意：仅允许使用绝对路径。 |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/) | 设置一个 Boolean 值，用于控制是否在请求中发送 DefaultCredentials。 |
| [set_UseTnef](./set_usetnef/) | 设置一个 boolean 值，用于控制消息是否以 TNEF 格式发送。注意，当加载的消息包含 tnef 时，消息现在会以 TNEF 格式发送。 |
| [ValidateCredentials (2 overloads)](./validatecredentials/) | 执行凭据验证 |

