---
title: "枚举 ImapSpecialFolderTypes"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapSpecialFolderTypes 枚举。表示特殊用途邮箱的枚举。更多细节请参见 RFC6154 http//tools.ietf.org/html/rfc6154"
type: docs
weight: 15300
url: /zh/net/aspose.email.clients.imap/imapspecialfoldertypes/
---
## ImapSpecialFolderTypes enumeration

表示特殊用途邮箱的枚举 更多详情请参见 RFC6154 http://tools.ietf.org/html/rfc6154

```csharp
public enum ImapSpecialFolderTypes
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotSpecified | `0` | 如果支持用于特殊用途邮箱的 IMAP LIST 扩展（RFC6154），则表示该邮箱是常规的，不用于特殊目的。 |
| All | `1` | 此邮箱展示用户邮件存储中的所有邮件。实现可能会省略某些邮件，例如可能位于 \\Trash 和 \\Junk 中的邮件。当支持此特殊用途时，几乎可以确定它代表一个虚拟邮箱。 |
| Archive | `2` | 此邮箱用于归档邮件。\"归档\" 邮箱的含义取决于服务器；通常，它用于将邮件从收件箱中移出，或以其他方式让邮件不妨碍用户，同时仍保持可访问性。 |
| Drafts | `3` | 此邮箱通常用于保存草稿邮件，即正在撰写但尚未发送的邮件。在某些服务器实现中，它可能是一个虚拟邮箱，包含其他邮箱中标记为 \"\\Draft\" 的邮件。或者，这仅是对客户端将草稿放置于此的建议。 |
| Flagged | `4` | 此邮箱展示所有以某种方式标记为 \"important\" 的邮件。当支持此特殊用途时，它可能代表一个虚拟邮箱，收集标记为 \"\\Flagged\" 的邮件（来自其他邮箱）。 |
| Junk | `5` | 此邮箱用于存放被视为垃圾邮件的邮件。某些服务器实现可能会自动将邮件放入此处。或者，这仅是对客户端垃圾邮件过滤器的建议。 |
| Sent | `6` | 此邮箱用于保存已发送邮件的副本。某些服务器实现可能会自动将邮件放入此处。或者，这仅是对客户端在此保存已发送邮件的建议。 |
| Trash | `7` | 此邮箱用于保存已删除或标记为删除的消息。在某些服务器实现中，这可能是一个虚拟邮箱，包含来自其他邮箱且带有 \"\\Deleted\" 消息标志的消息。或者，这可能只是对选择不使用 IMAP \"\\Deleted\" 模型的客户端的建议，指示其将此作为垃圾箱位置。在严格遵循 IMAP \"\\Deleted\" 模型的服务器实现中，可能不支持此特殊用途。 |
| Important | `8` | 此邮箱用于保存已标记为重要的消息。\"\\Important\" 邮箱属性表示该邮箱包含对用户可能重要的消息。在同样支持 \"$Important\" 关键字的实现中，此特殊用途可能表示一个虚拟邮箱，收集来自其他邮箱且带有 \"$Important\" 关键字的消息。在其他实现中，系统可能基于与 \"$Important\" 关键字相同的启发式规则自动将消息放入其中。\"\\Important\" 与 \"\\Flagged\" 在邮箱之间的区别类似于 \"$Important\" 与 \"\\Flagged\" 在消息之间的区别。 https://tools.ietf.org/html/rfc8457 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


