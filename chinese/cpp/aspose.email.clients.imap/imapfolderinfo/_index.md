---
title: "Aspose::Email::Clients::Imap::ImapFolderInfo 类"
linktitle: "ImapFolderInfo"
articleTitle: "ImapFolderInfo"
second_title: "Aspose.Email for C++"
description: "表示 IMAP 文件夹。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/imapfolderinfo/
---

## ImapFolderInfo class

表示 IMAP 文件夹。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ImapFolderInfo (2 overloads)](./imapfolderinfo/) | 初始化 ImapFolderInfo 类的新实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_Delimiter](./get_delimiter/) | 获取用于分隔此文件夹下层级的字符串。它通常包含 '/' 或 '.'。此值仅在通过调用 GetFolderList 方法返回的文件夹中设置。对于 GetFolderInfo 方法和 CurrentFolder 属性，将抛出异常。 |
| [get_Flags](./get_flags/) | 获取适用于此邮箱的标志 |
| [get_FolderType](./get_foldertype/) | 获取文件夹作为特殊文件夹时的用途信息。仅在服务器支持 IMAP LIST: Special-Use Mailboxes (rfc6154) 时此选项可用。更多信息请参见：http://tools.ietf.org/html/rfc6154 |
| [get_HasChildren](./get_haschildren/) | 获取指示文件夹是否包含子文件夹的值。仅在服务器支持 IMAP4 LIST Command Extensions (rfc5258) 时此选项可用。更多信息请参见：http://tools.ietf.org/html/rfc5258。如果值为 true，则表示该文件夹拥有当前已认证用户可访问的子文件夹；否则为 false。 |
| [get_HighestModSequence](./get_highestmodsequence/) | 获取邮箱中所有消息的数量。更多信息请参见：https://tools.ietf.org/html/rfc7162 |
| [get_Marked](./get_marked/) | 获取指示此文件夹是否被标记的值。 |
| [get_Name](./get_name/) | 获取文件夹的名称。 |
| [get_NewMessageCount](./get_newmessagecount/) | 获取新消息的数量。 |
| [get_NoInferiors](./get_noinferiors/) | 获取指示此文件夹是否可以拥有子层级的值。如果为 True，则表示当前不存在子层级，且将来也无法创建。 |
| [get_NoModSeq](./get_nomodseq/) | 获取指示邮箱是否支持 mod-sequences 的值。仅在服务器支持 CONDSTORE 扩展时此属性有效。请阅读更多：https://tools.ietf.org/html/rfc4551#section-3.1.2 |
| [get_NonExistent](./get_nonexistent/) | 获取指示文件夹名称是否指向已存在文件夹的值。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [get_PermanentFlags](./get_permanentflags/) | 获取可以永久更改的消息标志。注意：如果此为空，则所有标志都可以永久更改。 |
| [get_ReadOnly](./get_readonly/) | 获取指示文件夹是否为只读的值。 |
| [get_RecentMessageCount](./get_recentmessagecount/) | 获取最近到达的消息数量。 |
| [get_Remote](./get_remote/) | 获取指示文件夹为远程邮箱的值。仅在服务器支持 IMAP4 LIST Command Extensions (rfc5258) 时此选项可用。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [get_Selectable](./get_selectable/) | 获取指示是否可以选择此文件夹的值。 |
| [get_Subscribed](./get_subscribed/) | 获取指示文件夹名称已订阅的值。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [get_TotalMessageCount](./get_totalmessagecount/) | 获取文件夹中的消息数量。 |
| [get_UIDNext](./get_uidnext/) | 获取邮箱的有效性 ID。 |
| [get_UidNotSticky](./get_uidnotsticky/) | 获取指示邮件存储是否不支持持久 UID 的值。此属性仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| [get_ValidityId](./get_validityid/) | 获取邮箱的有效性 ID。 |
| [set_Delimiter](./set_delimiter/) | 获取用于分隔此文件夹下层级的字符串。它通常包含 '/' 或 '.'。此值仅在通过调用 GetFolderList 方法返回的文件夹中设置。对于 GetFolderInfo 方法和 CurrentFolder 属性，将抛出异常。 |
| [set_Flags](./set_flags/) | 设置适用于此邮箱的标志。 |
| [set_FolderType](./set_foldertype/) | 获取文件夹作为特殊文件夹时的用途信息。仅在服务器支持 IMAP LIST: Special-Use Mailboxes (rfc6154) 时此选项可用。更多信息请参见：http://tools.ietf.org/html/rfc6154 |
| [set_HasChildren](./set_haschildren/) | 获取指示文件夹是否包含子文件夹的值。仅在服务器支持 IMAP4 LIST Command Extensions (rfc5258) 时此选项可用。更多信息请参见：http://tools.ietf.org/html/rfc5258。如果值为 true，则表示该文件夹拥有当前已认证用户可访问的子文件夹；否则为 false。 |
| [set_HighestModSequence](./set_highestmodsequence/) | 获取邮箱中所有消息的数量。更多信息请参见：https://tools.ietf.org/html/rfc7162 |
| [set_Marked](./set_marked/) | 获取指示此文件夹是否被标记的值。 |
| [set_Name](./set_name/) | 获取文件夹的名称。 |
| [set_NewMessageCount](./set_newmessagecount/) | 获取新消息的数量。 |
| [set_NoInferiors](./set_noinferiors/) | 获取指示此文件夹是否可以拥有子层级的值。如果为 True，则表示当前不存在子层级，且将来也无法创建。 |
| [set_NoModSeq](./set_nomodseq/) | 获取指示邮箱是否支持 mod-sequences 的值。仅在服务器支持 CONDSTORE 扩展时此属性有效。请阅读更多：https://tools.ietf.org/html/rfc4551#section-3.1.2 |
| [set_NonExistent](./set_nonexistent/) | 获取指示文件夹名称是否指向已存在文件夹的值。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [set_PermanentFlags](./set_permanentflags/) | 设置可以永久更改的消息标志。注意：如果此为空，则所有标志都可以永久更改。 |
| [set_ReadOnly](./set_readonly/) | 获取指示文件夹是否为只读的值。 |
| [set_RecentMessageCount](./set_recentmessagecount/) | 获取最近到达的消息数量。 |
| [set_Remote](./set_remote/) | 获取指示文件夹为远程邮箱的值。仅在服务器支持 IMAP4 LIST Command Extensions (rfc5258) 时此选项可用。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [set_Selectable](./set_selectable/) | 获取指示是否可以选择此文件夹的值。 |
| [set_Subscribed](./set_subscribed/) | 获取指示文件夹名称已订阅的值。更多信息请参见：http://tools.ietf.org/html/rfc5258 |
| [set_TotalMessageCount](./set_totalmessagecount/) | 获取文件夹中的消息数量。 |
| [set_UIDNext](./set_uidnext/) | 获取邮箱的有效性 ID。 |
| [set_UidNotSticky](./set_uidnotsticky/) | 获取指示邮件存储是否不支持持久 UID 的值。此属性仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| [set_ValidityId](./set_validityid/) | 获取邮箱的有效性 ID。 |
| [ToString](./tostring/) | 返回表示当前对象的字符串。 |
| [Aspose::Email::Clients::Imap::Commands::AppendMessagesGrCommand](./asposeemailclientsimapcommandsappendmessagesgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::BackupGrCommand](./asposeemailclientsimapcommandsbackupgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ConnectGrCommand](./asposeemailclientsimapcommandsconnectgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::DeleteCommand](./asposeemailclientsimapcommandsdeletecommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::FetchMessageInfoCollectionCommand](./asposeemailclientsimapcommandsfetchmessageinfocollectioncommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListCommand](./asposeemailclientsimapcommandslistcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListFoldersGrCommand](./asposeemailclientsimapcommandslistfoldersgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListMessagesByPageGrCommand](./asposeemailclientsimapcommandslistmessagesbypagegrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListMessagesGrCommand](./asposeemailclientsimapcommandslistmessagesgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::MoveFolderGrCommand](./asposeemailclientsimapcommandsmovefoldergrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::RestoreGrCommand](./asposeemailclientsimapcommandsrestoregrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::SelectCommand](./asposeemailclientsimapcommandsselectcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::SelectFolderGrCommand](./asposeemailclientsimapcommandsselectfoldergrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::StatusCommand](./asposeemailclientsimapcommandsstatuscommand/) |  |
| [ImapConnection](./imapconnection/) |  |
| [InBox](./inbox/) | 获取收件箱名称。 |

