---
title: "ImapSpecialFolderTypes"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 520
url: /zh/python-net/aspose.email.clients.imap/imapspecialfoldertypes/
---

## ImapSpecialFolderTypes enumeration

表示特殊用途邮箱的枚举<br/>            更多详情请参见 RFC6154 <br/>            http://tools.ietf.org/html/rfc6154

## Members
| 成员名称 | 描述 |
| :- | :- |
| NOT_SPECIFIED | 如果支持 IMAP LIST 扩展用于特殊用途邮箱 (RFC6154)，则表示该邮箱是普通的，并且不用于特殊目的。 |
| ALL | 此邮箱展示用户邮件存储中的所有消息。 <br/>            实现可能会省略某些消息，例如可能位于 \Trash 和 \Junk 中的消息。  <br/>            当支持此特殊用途时，几乎可以确定它代表一个虚拟邮箱。 |
| ARCHIVE | 此邮箱用于归档消息。<br/>            “归档”邮箱的含义取决于服务器；通常，它用于将消息从收件箱中移出，<br/>            或者以其他方式让它们不妨碍用户，同时仍保持可访问。 |
| DRAFTS | 此邮箱通常用于保存草稿消息，即正在撰写但尚未发送的消息。<br/>            在某些服务器实现中，它可能是一个虚拟邮箱，包含来自其他邮箱且标记为 "\\Draft" 的消息。  <br/>            或者，这仅是对客户端将草稿放置于此的建议。 |
| FLAGGED | 此邮箱展示所有以某种方式标记为 “important” 的消息。<br/>            当支持此特殊用途时，它可能代表一个虚拟邮箱，收集来自其他邮箱且标记为 "\\Flagged" 的消息。 |
| JUNK | 此邮箱用于存放被视为垃圾邮件的消息。<br/>            某些服务器实现可能会自动将消息放入此处。  <br/>            或者，这仅是对客户端垃圾邮件过滤器的建议。 |
| SENT | 此邮箱用于保存已发送消息的副本。<br/>            某些服务器实现可能会自动将消息放入此处。  <br/>            或者，这仅是对客户端在此保存已发送消息的建议。 |
| TRASH | 此邮箱用于保存已删除或标记为删除的消息。<br/>            在某些服务器实现中，它可能是一个虚拟邮箱，包含来自其他邮箱且标记为 "\\Deleted" 的消息。 <br/>            或者，这仅是对选择不使用 IMAP "\\Deleted" 模型的客户端将此作为垃圾箱位置的建议。  <br/>            在严格遵循 IMAP "\\Deleted" 模型的服务器实现中，可能不支持此特殊用途。 |
| IMPORTANT | 此邮箱用于保存被标记为重要的消息。<br/>            “\\Important” 邮箱属性表示该邮箱包含可能对用户重要的消息。<br/>            在同时支持 “$Important” 关键字的实现中，此特殊用途可能代表一个虚拟邮箱，收集来自其他邮箱且标记为 “$Important” 的消息。 <br/>            在其他实现中，系统可能会基于与 “$Important” 关键字相同的启发式规则自动将消息放入此处。  <br/>            对于邮箱而言，“\\Important” 与 “\\Flagged” 的区别类似于消息中 “$Important” 与 “\\Flagged” 的区别。<br/>            https://tools.ietf.org/html/rfc8457 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

