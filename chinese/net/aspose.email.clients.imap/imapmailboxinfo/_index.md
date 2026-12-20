---
title: "类 ImapMailboxInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapMailboxInfo 类。包含一组特殊用途的邮箱。"
type: docs
weight: 15160
url: /zh/net/aspose.email.clients.imap/imapmailboxinfo/
---
## ImapMailboxInfo class

包含一组特殊用途的邮箱

```csharp
public class ImapMailboxInfo
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [AllMessages](../../aspose.email.clients.imap/imapmailboxinfo/allmessages/) { get; } | 获取邮箱，呈现用户消息存储中的所有邮件。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。 |
| [ArchivedMessages](../../aspose.email.clients.imap/imapmailboxinfo/archivedmessages/) { get; } | 获取用于归档邮件的邮箱。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。 |
| [DraftMessages](../../aspose.email.clients.imap/imapmailboxinfo/draftmessages/) { get; } | 获取用于保存草稿邮件的邮箱，通常是正在撰写但尚未发送的邮件。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。 |
| [FlaggedMessages](../../aspose.email.clients.imap/imapmailboxinfo/flaggedmessages/) { get; } | 获取呈现所有以某种方式标记为“重要”的邮件的邮箱。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。 |
| [Important](../../aspose.email.clients.imap/imapmailboxinfo/important/) { get; } | 获取用于保存已标记为重要的邮件的邮箱。请注意，如果服务器不支持 rfc8457 或文件夹尚未创建，此值可能为 null。 |
| [Inbox](../../aspose.email.clients.imap/imapmailboxinfo/inbox/) { get; } | 获取用于保存接收邮件的邮箱。 |
| [JunkMessages](../../aspose.email.clients.imap/imapmailboxinfo/junkmessages/) { get; } | 获取用于保存被视为垃圾邮件的邮件的邮箱。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。 |
| [SentMessages](../../aspose.email.clients.imap/imapmailboxinfo/sentmessages/) { get; } | 获取用于保存已发送邮件副本的邮箱。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。 |
| [Trash](../../aspose.email.clients.imap/imapmailboxinfo/trash/) { get; } | 获取用于保存已删除或标记为删除的邮件的邮箱。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ToArray](../../aspose.email.clients.imap/imapmailboxinfo/toarray/)() | 获取已存在的知名文件夹数组。如果知名文件夹为 null，则不会包含在数组中。 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


