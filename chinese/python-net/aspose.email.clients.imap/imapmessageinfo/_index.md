---
title: "ImapMessageInfo"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 190
url: /zh/python-net/aspose.email.clients.imap/imapmessageinfo/
---

## ImapMessageInfo class

表示一个 Imap 消息对象。

ImapMessageInfo 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| headers | 获取电子邮件的 Headers。 |
| subject | 获取电子邮件的 Subject。 |
| message_id | 获取消息 ID。 |
| to | 获取电子邮件的收件人。 |
| cc | 获取电子邮件的 CC。 |
| bcc | 获取电子邮件的密件抄送。 |
| reply_to | 获取应对本消息进行回复的地址列表。 |
| from_address | 获取本消息的作者列表。 |
| sender | 获取本消息的发送者。 |
| size | 获取电子邮件的大小。 |
| date | 起始日期指定了消息创建者标记消息已完成并准备进入邮件投递系统的日期和时间。<br/>            例如，这可能是用户在应用程序中点击 “send” 或 “submit” 按钮的时刻。<br/>            无论如何，它并非用于表示消息实际传输的时间，<br/>            而是表示人类或其他创建者将消息定稿、准备传输的时间，<br/>            已准备好进行传输。<br/>            （例如，未连接网络的便携电脑用户可能会将消息排队等待发送。<br/>            起始日期应包含用户将消息排队的日期和时间，<br/>            而不是用户连接网络发送消息的时间。） |
| list_unsubscribe | List-Unsubscribe 字段描述了用于直接退订用户（将其从列表中移除）的命令（最好使用邮件）。<br/>            更多详情请参见 https://tools.ietf.org/html/rfc2369 |
| properties | 获取一个 MAPI 属性。 |
| parent_folder | 获取消息的父文件夹 |
| internal_date | 服务器上消息的内部日期和时间。 <br/>            这不是 [RFC-2822] 标头中的日期和时间，而是反映消息何时被接收的日期和时间。  <br/>            - 对于通过 [SMTP] 递送的消息，此应为根据 [SMTP] 定义的消息最终递送的日期和时间。  <br/>            - 对于通过 IMAP4rev1 COPY 命令递送的消息，此应为源消息的内部日期和时间。<br/>            - 对于通过 IMAP4rev1 APPEND 命令递送的消息，此应为 APPEND 命令描述中指定的日期和时间。<br/>            - 其他所有情况均由实现决定。 |
| modification_sequence | 获取此消息的修改序列。 <br/>            更多信息请参见：https://tools.ietf.org/html/rfc7162 |
| flags | 获取消息标志。 |
| answered | 获取一个值，指示 <br/>            Flags 属性是否包含 Answered 标志。 |
| deleted | 获取一个值，指示 <br/>            Flags 属性是否包含 Deleted 标志。 |
| draft | 获取一个值，指示 <br/>            Flags 属性是否包含 Draft 标志。 |
| flagged | 获取一个值，指示<br/>            Flags 属性是否包含 Flagged 标志。 |
| recent | 获取一个值，指示<br/>            Flags 属性是否包含 Recent 标志。 |
| is_read | 获取一个值，指示<br/>            Flags 属性是否包含 Read 标志。 |
| conversation_id | 获取一个值，指示会话 ID。 |
| sequence_number | 获取消息序列号。 |
| unique_id | 获取消息唯一 ID。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| contains_keyword(flag) |  |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

