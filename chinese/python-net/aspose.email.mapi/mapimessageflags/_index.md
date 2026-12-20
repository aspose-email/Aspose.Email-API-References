---
title: "MapiMessageFlags"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 1140
url: /zh/python-net/aspose.email.mapi/mapimessageflags/
---

## MapiMessageFlags enumeration

MapiMessageFlags.

## Members
| 成员名称 | 描述 |
| :- | :- |
| ZERO |  |
| READ | 该消息已标记为已读。 |
| UNMODIFIED | 自首次保存（如果未发送）或已发送后（如果已发送）以来，消息未被修改。 |
| SUBMIT | 该消息因调用 IMessage::SubmitMessage 而被标记为发送。<br/>            消息存储提供程序设置此标志；客户端只有只读访问权限。 |
| UNSENT | 该消息仍在撰写中。它已保存，但尚未发送。 |
| HASATTACH | 该消息至少有一个附件。 |
| FROMME | 收到该消息的用户也是发送该消息的用户。 |
| ASSOCIATED | MSGFLAG_ASSOCIATED. |
| RESEND | 该消息包含一个带有未送达报告的重新发送请求。 |
| NOTIFYREAD | 发送该消息的用户已请求在收件人首次阅读时收到通知。 |
| NOTIFYUNREAD | 发送此消息的用户已请求在收件人在阅读前删除它或 Message 对象过期时发送通知。 |
| EVERREAD | 该消息已被读取至少一次。此标志由服务器在每次 ... 时设置或清除。 |
| ORIGIN_X400 | 传入的消息通过 X.400 链接到达。 |
| ORIGIN_INTERNET | 传入的消息通过 Internet 到达。 |
| ORIGIN_MISC_EXT | 传入的消息通过除 X.400 或 Internet 之外的外部链接到达。 |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

