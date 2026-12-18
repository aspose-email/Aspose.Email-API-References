---
title: "MapiMessageFlags 枚举"
linktitle: "MapiMessageFlags"
articleTitle: "MapiMessageFlags"
second_title: "Aspose.Email for C++"
description: "MapiMessageFlags。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapimessageflags/
---

## MapiMessageFlags enumeration (15 values)

MapiMessageFlags。

| 值 | 描述 |
| --- | --- |
| MSGFLAG_ZERO |  |
| MSGFLAG_READ | 该消息已标记为已阅读。 |
| MSGFLAG_UNMODIFIED | 自首次保存（如果未发送）或已投递（如果已发送）以来，消息未被修改。 |
| MSGFLAG_SUBMIT | 该消息因调用 IMessage::SubmitMessage 而被标记为发送。消息存储提供者设置此标志；客户端仅具有只读访问权限。 |
| MSGFLAG_UNSENT | 该消息仍在撰写中。已保存，但尚未发送。 |
| MSGFLAG_HASATTACH | 该消息至少有一个附件。 |
| MSGFLAG_FROMME | 接收该消息的用户也是发送该消息的用户。 |
| MSGFLAG_ASSOCIATED | MSGFLAG_ASSOCIATED。 |
| MSGFLAG_RESEND | 该消息包含请求重新发送操作的非投递报告。 |
| MSGFLAG_NOTIFYREAD | 发送此消息的用户已请求在收件人首次阅读时进行通知。 |
| MSGFLAG_NOTIFYUNREAD | 发送此消息的用户已请求在收件人在阅读前删除它或 Message 对象过期时进行通知。 |
| MSGFLAG_EVERREAD | 该消息已被阅读至少一次。每当 MSGFLAG_READ 标志被设置或清除时，服务器会设置或清除此标志。 |
| MSGFLAG_ORIGIN_X400 | 该入站消息通过 X.400 链接到达。 |
| MSGFLAG_ORIGIN_INTERNET | 该入站消息通过 Internet 到达。 |
| MSGFLAG_ORIGIN_MISC_EXT | 该入站消息通过除 X.400 或 Internet 之外的外部链接到达。 |

