---
title: Class JmapFolderInfo
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Clients.Jmap.JmapFolderInfo class. A named set of Emails JMAPs analogue of a mail folder / IMAP mailbox. Toplevel addressable JMAP data type
type: docs
weight: 15610
url: /net/aspose.email.clients.jmap/jmapfolderinfo/
---
## JmapFolderInfo class

A named set of Emails (JMAP's analogue of a mail folder / IMAP mailbox). Top-level, addressable JMAP data type.

```csharp
public class JmapFolderInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [JmapFolderInfo](jmapfolderinfo/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Id](../../aspose.email.clients.jmap/jmapfolderinfo/id/) { get; } | Server-assigned identifier for the mailbox. Omitted when constructing a create payload. |
| [IsSubscribed](../../aspose.email.clients.jmap/jmapfolderinfo/issubscribed/) { get; } | Indicates whether the client is subscribed to this mailbox. Default is false. |
| [MyRights](../../aspose.email.clients.jmap/jmapfolderinfo/myrights/) { get; } | Rights the authenticated user has on this mailbox. Server-assigned; omitted when constructing a create payload. |
| [Name](../../aspose.email.clients.jmap/jmapfolderinfo/name/) { get; } | The name of the mailbox. Required. |
| [ParentId](../../aspose.email.clients.jmap/jmapfolderinfo/parentid/) { get; } | Identifier of the parent mailbox, or null if this mailbox has no parent. |
| [Role](../../aspose.email.clients.jmap/jmapfolderinfo/role/) { get; } | Role of the mailbox (e.g., inbox, sent, drafts, trash, junk, archive), or null if none. |
| [SortOrder](../../aspose.email.clients.jmap/jmapfolderinfo/sortorder/) { get; } | Sort order of the mailbox. Default is 0. |
| [TotalEmails](../../aspose.email.clients.jmap/jmapfolderinfo/totalemails/) { get; } | Total number of emails in the mailbox. Server-assigned; omitted when constructing a create payload. |
| [TotalThreads](../../aspose.email.clients.jmap/jmapfolderinfo/totalthreads/) { get; } | Total number of threads in the mailbox. Server-assigned; omitted when constructing a create payload. |
| [UnreadEmails](../../aspose.email.clients.jmap/jmapfolderinfo/unreademails/) { get; } | Number of unread emails in the mailbox. Server-assigned; omitted when constructing a create payload. |
| [UnreadThreads](../../aspose.email.clients.jmap/jmapfolderinfo/unreadthreads/) { get; } | Number of unread threads in the mailbox. Server-assigned; omitted when constructing a create payload. |

### See Also

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


