---
title: "枚举 MapiMessageFlags"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiMessageFlags 枚举。定义消息的标志，例如已读、未发送或有附件。可以组合这些值。"
type: docs
weight: 17420
url: /zh/net/aspose.email.mapi/mapimessageflags/
---
## MapiMessageFlags enumeration

定义消息的标志，例如已读、未发送或有附件。可以组合这些值。

```csharp
[Flags]
public enum MapiMessageFlags : long
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| MSGFLAG_ZERO | `0` | 未设置任何标志。 |
| MSGFLAG_READ | `1` | 该消息标记为已读。 |
| MSGFLAG_UNMODIFIED | `2` | 自首次保存（如果未发送）或已投递（如果已发送）以来，消息未被修改。 |
| MSGFLAG_SUBMIT | `4` | 消息已排队等待发送。由消息存储设置。 |
| MSGFLAG_UNSENT | `8` | 消息仍在撰写中。已保存，但尚未发送。 |
| MSGFLAG_HASATTACH | `10` | 消息至少有一个附件。 |
| MSGFLAG_FROMME | `20` | 接收该消息的用户也是发送该消息的用户。 |
| MSGFLAG_ASSOCIATED | `40` | 该消息是文件夹关联信息（FAI）消息，对用户隐藏。 |
| MSGFLAG_RESEND | `80` | 该消息包含带有未送达报告的重新发送请求。 |
| MSGFLAG_NOTIFYREAD | `100` | 发送此消息的用户已请求在收件人首次阅读时进行通知。 |
| MSGFLAG_NOTIFYUNREAD | `200` | 发送此消息的用户已请求在收件人在阅读前删除它或消息对象过期时进行通知。 |
| MSGFLAG_EVERREAD | `400` | 该消息已被阅读至少一次。 |
| MSGFLAG_ORIGIN_X400 | `1000` | 传入的消息通过 X.400 链接到达。 |
| MSGFLAG_ORIGIN_INTERNET | `2000` | 传入的消息通过互联网到达。 |
| MSGFLAG_ORIGIN_MISC_EXT | `8000` | 传入的消息通过除 X.400 或互联网之外的外部链接到达。 |

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


