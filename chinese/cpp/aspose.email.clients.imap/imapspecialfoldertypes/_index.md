---
title: "ImapSpecialFolderTypes 枚举"
linktitle: "ImapSpecialFolderTypes"
articleTitle: "ImapSpecialFolderTypes"
second_title: "Aspose.Email for C++"
description: "表示特殊用途邮箱的枚举。更多细节请参见 RFC6154 http://tools.ietf.org/html/rfc6154"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/imapspecialfoldertypes/
---

## ImapSpecialFolderTypes enumeration (9 values)

表示特殊用途邮箱的枚举。更多细节请参见 RFC6154 http://tools.ietf.org/html/rfc6154

| 值 | 描述 |
| --- | --- |
| 未指定 | 如果支持用于特殊用途邮箱的 IMAP LIST 扩展（RFC6154），则表示该邮箱是常规的，不用于特殊目的。 |
| 全部 | 此邮箱展示用户消息存储中的所有消息。实现可能会省略某些消息，例如可能位于 \\Trash 和 \\Junk 的消息。当支持此特殊用途时，几乎可以确定它代表一个虚拟邮箱。 |
| 存档 | 此邮箱用于存档消息。\"存档\" 邮箱的含义取决于服务器；通常，它用于将消息从收件箱中移出，或以其他方式让它们不妨碍用户，同时仍保持可访问。 |
| 草稿 | 此邮箱通常用于保存草稿消息，即正在撰写但尚未发送的消息。在某些服务器实现中，它可能是一个虚拟邮箱，包含其他邮箱中标记为 \"\\Draft\" 的消息。或者，这仅是对客户端的建议，将草稿放置于此。 |
| 已标记 | 此邮箱展示所有以某种方式标记为 \"important\" 的消息。当支持此特殊用途时，它可能代表一个虚拟邮箱，收集标记为 \"\\Flagged\" 的消息（来自其他邮箱）。 |
| 垃圾邮件 | 此邮箱用于存放被视为垃圾邮件的消息。某些服务器实现可能会自动将消息放入此处。或者，这仅是对客户端垃圾邮件过滤器的建议。 |
| 已发送 | 此邮箱用于保存已发送消息的副本。某些服务器实现可能会自动将消息放入此处。或者，这仅是对客户端的建议，将已发送的消息保存在此。 |
| 已删除 | 此邮箱用于保存已删除或标记为删除的消息。在某些服务器实现中，它可能是一个虚拟邮箱，包含其他邮箱中标记为 \"\\Deleted\" 的消息。或者，这仅是对选择不使用 IMAP \"\\Deleted\" 模型的客户端的建议，将此作为其垃圾位置。在严格遵循 IMAP \"\\Deleted\" 模型的服务器实现中，可能不支持此特殊用途。 |
| 重要 | 此邮箱用于保存已标记为重要的邮件。"\\Important" 邮箱属性表示该邮箱包含可能对用户重要的邮件。在同样支持 "$Important" 关键字的实现中，这种特殊用法可能表示一个虚拟邮箱，用于收集标有 "$Important" 关键字的邮件（来自其他邮箱）。在其他实现中，系统可能会基于与 "$Important" 关键字相同的启发式规则自动将邮件放入该邮箱。"\\Important" 与 "\\Flagged" 在邮箱中的区别类似于 "$Important" 与 "\\Flagged" 在邮件中的区别。 https://tools.ietf.org/html/rfc8457 |

