---
title: "类 Pop3MessageInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Pop3.Pop3MessageInfo 类。Pop3MessageInfo 表示从 Pop3 服务器获取的电子邮件信息"
type: docs
weight: 15840
url: /zh/net/aspose.email.clients.pop3/pop3messageinfo/
---
## Pop3MessageInfo class

Pop3MessageInfo 表示从 POP3 服务器获取的电子邮件信息。

```csharp
public sealed class Pop3MessageInfo : MessageInfoBase
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Bcc](../../aspose.email.clients/messageinfobase/bcc/) { get; } | 获取 E-Mail 消息的密送（Blind Carbon Copy）。 |
| virtual [CC](../../aspose.email.clients/messageinfobase/cc/) { get; } | 获取 E-Mail 消息的抄送（CC）。 |
| virtual [Date](../../aspose.email.clients/messageinfobase/date/) { get; } | 原始日期指定了消息创建者标记消息已完成并准备进入邮件投递系统的日期和时间。例如，这可能是用户在应用程序中点击 "send" 或 "submit" 按钮的时间。无论如何，它并不旨在表示消息实际传输的时间，而是表示人类或其他创建者将消息置于最终形式、准备传输的时间。（例如，未连接网络的便携电脑用户可能会将消息排队等待发送。原始日期应包含用户排队发送消息的日期和时间，而不是用户连接网络发送消息的时间。） |
| [From](../../aspose.email.clients/messageinfobase/from/) { get; } | 获取此消息的作者列表。 |
| [Headers](../../aspose.email.clients/messageinfobase/headers/) { get; } | 获取 E-Mail 消息的标题（Headers）。 |
| [ListUnsubscribe](../../aspose.email.clients/messageinfobase/listunsubscribe/) { get; } | List-Unsubscribe 字段描述了用于直接退订用户（将其从列表中移除）的命令（最好使用邮件）。更多详情请参见 https://tools.ietf.org/html/rfc2369 |
| [MessageId](../../aspose.email.clients/messageinfobase/messageid/) { get; } | 获取消息 ID。 |
| virtual [Properties](../../aspose.email.clients/messageinfobase/properties/) { get; } | 获取 MAPI 属性。 |
| [ReplyTo](../../aspose.email.clients/messageinfobase/replyto/) { get; } | 获取应对该消息进行回复的地址列表。 |
| [Sender](../../aspose.email.clients/messageinfobase/sender/) { get; } | 获取此消息的发件人。 |
| [SequenceNumber](../../aspose.email.clients.pop3/pop3messageinfo/sequencenumber/) { get; } | 获取电子邮件消息的序列号。 |
| [Size](../../aspose.email.clients/messageinfobase/size/) { get; } | 获取电子邮件消息的大小。 |
| [Subject](../../aspose.email.clients/messageinfobase/subject/) { get; } | 获取电子邮件消息的主题。 |
| virtual [To](../../aspose.email.clients/messageinfobase/to/) { get; } | 获取电子邮件消息的收件人。 |
| [UniqueId](../../aspose.email.clients.pop3/pop3messageinfo/uniqueid/) { get; } | 获取电子邮件消息的唯一标识。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/messageinfobase/dispose/)() | 执行与释放、解除或重置非托管资源相关的任务。 |
| override [ToString](../../aspose.email.clients.pop3/pop3messageinfo/tostring/)() | 返回表示当前对象的字符串。 |

### 另请参见

* class [MessageInfoBase](../../aspose.email.clients/messageinfobase/)
* namespace [Aspose.Email.Clients.Pop3](../../aspose.email.clients.pop3/)
* assembly [Aspose.Email](../../)


