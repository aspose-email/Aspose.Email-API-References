---
title: "类 JmapMessageInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Jmap.JmapMessageInfo 类。JMAP 邮件的元数据。Id 与 MIME MessageId 不同。"
type: docs
weight: 15660
url: /zh/net/aspose.email.clients.jmap/jmapmessageinfo/
---
## JmapMessageInfo class

JMAP 邮件的元数据。Id 与 MIME MessageId 不同。

```csharp
public sealed class JmapMessageInfo : MessageInfoBase
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [AccountId](../../aspose.email.clients.jmap/jmapmessageinfo/accountid/) { get; } | 获取包含此电子邮件的账户。 |
| virtual [Bcc](../../aspose.email.clients/messageinfobase/bcc/) { get; } | 获取 E-Mail 消息的密送（Blind Carbon Copy）。 |
| [BlobId](../../aspose.email.clients.jmap/jmapmessageinfo/blobid/) { get; } | 获取完整的 MIME Blob ID。 |
| virtual [CC](../../aspose.email.clients/messageinfobase/cc/) { get; } | 获取 E-Mail 消息的抄送（CC）。 |
| virtual [Date](../../aspose.email.clients/messageinfobase/date/) { get; } | 原始日期指定了消息创建者标记消息已完成并准备进入邮件投递系统的日期和时间。例如，这可能是用户在应用程序中点击 "send" 或 "submit" 按钮的时间。无论如何，它并不旨在表示消息实际传输的时间，而是表示人类或其他创建者将消息置于最终形式、准备传输的时间。（例如，未连接网络的便携电脑用户可能会将消息排队等待发送。原始日期应包含用户排队发送消息的日期和时间，而不是用户连接网络发送消息的时间。） |
| [FolderIds](../../aspose.email.clients.jmap/jmapmessageinfo/folderids/) { get; } | 获取文件夹成员资格的只读列表。 |
| [From](../../aspose.email.clients/messageinfobase/from/) { get; } | 获取此消息的作者列表。 |
| [HasAttachments](../../aspose.email.clients.jmap/jmapmessageinfo/hasattachments/) { get; } | 获取消息是否包含附件。 |
| [Headers](../../aspose.email.clients/messageinfobase/headers/) { get; } | 获取 E-Mail 消息的标题（Headers）。 |
| [Id](../../aspose.email.clients.jmap/jmapmessageinfo/id/) { get; } | 获取 JMAP 邮件 ID。 |
| [Keywords](../../aspose.email.clients.jmap/jmapmessageinfo/keywords/) { get; } | 获取关键字的只读列表，包括未知的自定义关键字。 |
| [ListUnsubscribe](../../aspose.email.clients/messageinfobase/listunsubscribe/) { get; } | List-Unsubscribe 字段描述了用于直接退订用户（将其从列表中移除）的命令（最好使用邮件）。更多详情请参见 https://tools.ietf.org/html/rfc2369 |
| [MessageId](../../aspose.email.clients/messageinfobase/messageid/) { get; } | 获取消息 ID。 |
| [Preview](../../aspose.email.clients.jmap/jmapmessageinfo/preview/) { get; } | 获取服务器生成的文本预览。 |
| virtual [Properties](../../aspose.email.clients/messageinfobase/properties/) { get; } | 获取 MAPI 属性。 |
| [ReceivedAt](../../aspose.email.clients.jmap/jmapmessageinfo/receivedat/) { get; } | 获取接收时间戳及其原始偏移（如果存在）。 |
| [ReplyTo](../../aspose.email.clients/messageinfobase/replyto/) { get; } | 获取应对该消息进行回复的地址列表。 |
| [Sender](../../aspose.email.clients/messageinfobase/sender/) { get; } | 获取此消息的发件人。 |
| [Size](../../aspose.email.clients/messageinfobase/size/) { get; } | 获取电子邮件消息的大小。 |
| [Subject](../../aspose.email.clients/messageinfobase/subject/) { get; } | 获取电子邮件消息的主题。 |
| [ThreadId](../../aspose.email.clients.jmap/jmapmessageinfo/threadid/) { get; } | 获取线程 ID。 |
| virtual [To](../../aspose.email.clients/messageinfobase/to/) { get; } | 获取电子邮件消息的收件人。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/messageinfobase/dispose/)() | 执行与释放、解除或重置非托管资源相关的任务。 |
| override [ToString](../../aspose.email.clients/messageinfobase/tostring/)() | 一个表示当前对象的字符串。 |

### 另请参见

* class [MessageInfoBase](../../aspose.email.clients/messageinfobase/)
* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


