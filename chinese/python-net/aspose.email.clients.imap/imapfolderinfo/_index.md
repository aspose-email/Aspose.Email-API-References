---
title: "ImapFolderInfo"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 130
url: /zh/python-net/aspose.email.clients.imap/imapfolderinfo/
---

## ImapFolderInfo class

表示一个 IMAP 文件夹。

ImapFolderInfo 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| selectable | 获取一个值，指示是否可以选择此文件夹。 |
| marked | 获取一个值，指示此文件夹是否被标记。 |
| has_children | 获取指示文件夹是否包含子文件夹的值。<br/>            仅当服务器支持 IMAP4 LIST 命令扩展 (rfc5258) 时此选项可用<br/>            更多信息: http://tools.ietf.org/html/rfc5258<br/>            如果值为 |
| folder_type | 获取有关文件夹用途的信息（如果它用作特殊文件夹）。<br/>            仅当服务器支持 IMAP LIST: Special-Use Mailboxes (rfc6154) 时此选项可用<br/>            更多信息: http://tools.ietf.org/html/rfc6154 |
| remote | 获取指示文件夹是远程邮箱的值。<br/>            仅当服务器支持 IMAP4 LIST 命令扩展 (rfc5258) 时此选项可用<br/>            更多信息: http://tools.ietf.org/html/rfc5258 |
| subscribed | 获取指示文件夹名称已订阅的值。<br/>            更多信息请参见: http://tools.ietf.org/html/rfc5258 |
| non_existent | 获取指示文件夹名称是否指向现有文件夹的值。<br/>            更多信息请参见: http://tools.ietf.org/html/rfc5258 |
| no_inferiors | 获取指示此文件夹是否可以拥有子级的值。 <br/>            如果是 |
| name | 获取文件夹的名称。 |
| new_message_count | 获取新邮件的数量。 |
| read_only | 获取指示文件夹是否为只读的值。 |
| recent_message_count | 获取最近收到的邮件数量。 |
| total_message_count | 获取文件夹中邮件的数量。 |
| validity_id | 获取邮箱的有效性 ID。 |
| uid_not_sticky | 获取指示邮件存储是否不支持持久 UID 的值<br/>            此属性仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| no_mod_seq | 获取指示邮箱是否支持 mod-sequences 的值。<br/>            此属性仅在服务器支持 CONDSTORE 扩展时有效。 <br/>            请阅读更多 https://tools.ietf.org/html/rfc4551#section-3.1.2 |
| highest_mod_sequence | 获取邮箱中所有邮件的值。<br/>            更多信息请参见: https://tools.ietf.org/html/rfc7162 |
| uid_next | 获取邮箱的有效性 ID。 |
| IN_BOX | 获取收件箱名称。 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

