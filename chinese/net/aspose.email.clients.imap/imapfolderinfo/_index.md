---
title: "类 ImapFolderInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapFolderInfo 类。表示一个 IMAP 文件夹"
type: docs
weight: 15110
url: /zh/net/aspose.email.clients.imap/imapfolderinfo/
---
## ImapFolderInfo class

表示一个 IMAP 文件夹。

```csharp
public sealed class ImapFolderInfo
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [FolderType](../../aspose.email.clients.imap/imapfolderinfo/foldertype/) { get; } | 获取文件夹用作特殊文件夹时的用途信息。仅在服务器支持 IMAP LIST: Special-Use Mailboxes（rfc6154）时此选项可用。了解更多：http://tools.ietf.org/html/rfc6154 |
| [HasChildren](../../aspose.email.clients.imap/imapfolderinfo/haschildren/) { get; } | 获取指示文件夹是否包含子文件夹的值。仅在服务器支持 IMAP4 LIST 命令扩展（rfc5258）时此选项可用。了解更多：http://tools.ietf.org/html/rfc5258 如果值为 `true`，则表示该文件夹具有当前已认证用户可访问的子文件夹；否则为 false。 |
| [HighestModSequence](../../aspose.email.clients.imap/imapfolderinfo/highestmodsequence/) { get; } | 获取邮箱中所有邮件的值。更多信息请参见：https://tools.ietf.org/html/rfc7162 |
| [Marked](../../aspose.email.clients.imap/imapfolderinfo/marked/) { get; } | 获取一个值，指示该文件夹是否被标记。 |
| [Name](../../aspose.email.clients.imap/imapfolderinfo/name/) { get; } | 获取文件夹的名称。 |
| [NewMessageCount](../../aspose.email.clients.imap/imapfolderinfo/newmessagecount/) { get; } | 获取新邮件的数量。 |
| [NoInferiors](../../aspose.email.clients.imap/imapfolderinfo/noinferiors/) { get; } | 获取一个值，指示此文件夹是否可以有子级。如果为 `True`，则当前不存在子级，未来也无法创建子级。 |
| [NoModSeq](../../aspose.email.clients.imap/imapfolderinfo/nomodseq/) { get; } | 获取一个值，指示邮箱是否支持 mod-sequences。此属性仅在服务器支持 CONDSTORE 扩展时有效。请阅读更多：https://tools.ietf.org/html/rfc4551#section-3.1.2 |
| [NonExistent](../../aspose.email.clients.imap/imapfolderinfo/nonexistent/) { get; } | 获取一个值，指示文件夹名称是否指向已存在的文件夹。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [ReadOnly](../../aspose.email.clients.imap/imapfolderinfo/readonly/) { get; } | 获取一个值，指示该文件夹是否为只读。 |
| [RecentMessageCount](../../aspose.email.clients.imap/imapfolderinfo/recentmessagecount/) { get; } | 获取最近收到的邮件数量。 |
| [Remote](../../aspose.email.clients.imap/imapfolderinfo/remote/) { get; } | 获取一个值，指示该文件夹是远程邮箱。仅当服务器支持 IMAP4 LIST Command Extensions（rfc5258）时此选项才可访问。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [Selectable](../../aspose.email.clients.imap/imapfolderinfo/selectable/) { get; } | 获取一个值，指示是否可以选择此文件夹。 |
| [Subscribed](../../aspose.email.clients.imap/imapfolderinfo/subscribed/) { get; } | 获取一个值，指示该文件夹名称已被订阅。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [TotalMessageCount](../../aspose.email.clients.imap/imapfolderinfo/totalmessagecount/) { get; } | 获取文件夹中的邮件数量。 |
| [UIDNext](../../aspose.email.clients.imap/imapfolderinfo/uidnext/) { get; } | 获取邮箱的有效性 ID。 |
| [UidNotSticky](../../aspose.email.clients.imap/imapfolderinfo/uidnotsticky/) { get; } | 获取一个值，指示邮件存储是否不支持持久化 UID。此属性仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多：https://tools.ietf.org/html/rfc4315 |
| [ValidityId](../../aspose.email.clients.imap/imapfolderinfo/validityid/) { get; } | 获取邮箱的有效性 ID。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.clients.imap/imapfolderinfo/tostring/)() | 返回表示当前对象的字符串。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [InBox](../../aspose.email.clients.imap/imapfolderinfo/inbox/) | 获取收件箱名称。 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


