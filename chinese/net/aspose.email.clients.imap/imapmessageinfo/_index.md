---
title: "类 ImapMessageInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapMessageInfo 类。表示一个 Imap 消息对象"
type: docs
weight: 15180
url: /zh/net/aspose.email.clients.imap/imapmessageinfo/
---
## ImapMessageInfo class

表示一个 Imap 消息对象。

```csharp
public sealed class ImapMessageInfo : MessageInfoBase
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Answered](../../aspose.email.clients.imap/imapmessageinfo/answered/) { get; } | 获取一个值，指示 Flags 属性是否包含 Answered 标志。 |
| virtual [Bcc](../../aspose.email.clients/messageinfobase/bcc/) { get; } | 获取 E-Mail 消息的密送（Blind Carbon Copy）。 |
| virtual [CC](../../aspose.email.clients/messageinfobase/cc/) { get; } | 获取 E-Mail 消息的抄送（CC）。 |
| [ConversationId](../../aspose.email.clients.imap/imapmessageinfo/conversationid/) { get; } | 获取一个值，指示会话 ID。 |
| virtual [Date](../../aspose.email.clients/messageinfobase/date/) { get; } | 原始日期指定了消息创建者标记消息已完成并准备进入邮件投递系统的日期和时间。例如，这可能是用户在应用程序中点击 "send" 或 "submit" 按钮的时间。无论如何，它并不旨在表示消息实际传输的时间，而是表示人类或其他创建者将消息置于最终形式、准备传输的时间。（例如，未连接网络的便携电脑用户可能会将消息排队等待发送。原始日期应包含用户排队发送消息的日期和时间，而不是用户连接网络发送消息的时间。） |
| [Deleted](../../aspose.email.clients.imap/imapmessageinfo/deleted/) { get; } | 获取一个值，指示 Flags 属性是否包含 Deleted 标志。 |
| [Draft](../../aspose.email.clients.imap/imapmessageinfo/draft/) { get; } | 获取一个值，指示 Flags 属性是否包含 Draft 标志。 |
| [ExtraParameters](../../aspose.email.clients.imap/imapmessageinfo/extraparameters/) { get; } | 获取消息的额外参数。 |
| [Flagged](../../aspose.email.clients.imap/imapmessageinfo/flagged/) { get; } | 获取一个值，指示 Flags 属性是否包含 Flagged 标志。 |
| [Flags](../../aspose.email.clients.imap/imapmessageinfo/flags/) { get; } | 获取消息标志。 |
| [From](../../aspose.email.clients/messageinfobase/from/) { get; } | 获取此消息的作者列表。 |
| [Headers](../../aspose.email.clients/messageinfobase/headers/) { get; } | 获取 E-Mail 消息的标题（Headers）。 |
| [InternalDate](../../aspose.email.clients.imap/imapmessageinfo/internaldate/) { get; } | 服务器上消息的内部日期和时间。这不是 [RFC-2822] 头部中的日期和时间，而是反映消息何时被接收的日期和时间。- 对于通过 [SMTP] 递送的消息，这应该是根据 [SMTP] 定义的消息最终递送的日期和时间。- 对于通过 IMAP4rev1 COPY 命令递送的消息，这应该是源消息的内部日期和时间。- 对于通过 IMAP4rev1 APPEND 命令递送的消息，这应该是 APPEND 命令描述中指定的日期和时间。- 其他所有情况均由实现定义。 |
| [IsRead](../../aspose.email.clients.imap/imapmessageinfo/isread/) { get; } | 获取一个值，指示 Flags 属性是否包含 Read 标志。 |
| [ListUnsubscribe](../../aspose.email.clients/messageinfobase/listunsubscribe/) { get; } | List-Unsubscribe 字段描述了用于直接退订用户（将其从列表中移除）的命令（最好使用邮件）。更多详情请参见 https://tools.ietf.org/html/rfc2369 |
| [MessageId](../../aspose.email.clients/messageinfobase/messageid/) { get; } | 获取消息 ID。 |
| [ModificationSequence](../../aspose.email.clients.imap/imapmessageinfo/modificationsequence/) { get; } | 获取此消息的修改序列。更多信息请参见：https://tools.ietf.org/html/rfc7162 |
| [ParentFolder](../../aspose.email.clients.imap/imapmessageinfo/parentfolder/) { get; } | 获取消息的父文件夹。 |
| virtual [Properties](../../aspose.email.clients/messageinfobase/properties/) { get; } | 获取 MAPI 属性。 |
| [Recent](../../aspose.email.clients.imap/imapmessageinfo/recent/) { get; } | 获取一个值，指示 Flags 属性是否包含 Recent 标志。 |
| [ReplyTo](../../aspose.email.clients/messageinfobase/replyto/) { get; } | 获取应对该消息进行回复的地址列表。 |
| [Sender](../../aspose.email.clients/messageinfobase/sender/) { get; } | 获取此消息的发件人。 |
| [SequenceNumber](../../aspose.email.clients.imap/imapmessageinfo/sequencenumber/) { get; } | 获取消息的序列号。 |
| [Size](../../aspose.email.clients/messageinfobase/size/) { get; } | 获取电子邮件消息的大小。 |
| [Subject](../../aspose.email.clients/messageinfobase/subject/) { get; } | 获取电子邮件消息的主题。 |
| virtual [To](../../aspose.email.clients/messageinfobase/to/) { get; } | 获取电子邮件消息的收件人。 |
| [UniqueId](../../aspose.email.clients.imap/imapmessageinfo/uniqueid/) { get; } | 获取消息的唯一 ID。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ContainsKeyword](../../aspose.email.clients.imap/imapmessageinfo/containskeyword/)(string) | 获取一个值，指示 Flags 属性是否包含 Keyword 标志。 |
| virtual [Dispose](../../aspose.email.clients/messageinfobase/dispose/)() | 执行与释放、解除或重置非托管资源相关的任务。 |
| override [ToString](../../aspose.email.clients.imap/imapmessageinfo/tostring/)() | 返回表示当前对象的字符串。 |

### 另请参见

* class [MessageInfoBase](../../aspose.email.clients/messageinfobase/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


