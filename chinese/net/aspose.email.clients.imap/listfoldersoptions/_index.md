---
title: "枚举 ListFoldersOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ListFoldersOptions 枚举。文件夹列表选择选项。请注意，仅在服务器支持 RFC 5258 IMAP LIST 命令扩展时才支持这些选项。更多详情请参见 https//tools.ietf.org/html/rfc5258"
type: docs
weight: 15320
url: /zh/net/aspose.email.clients.imap/listfoldersoptions/
---
## ListFoldersOptions enumeration

文件夹列表选择选项 请注意，此选项仅在服务器支持 RFC 5258 \"IMAP LIST Command Extensions\" 时可用。更多详情请参见 https://tools.ietf.org/html/rfc5258

```csharp
[Flags]
public enum ListFoldersOptions
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未定义 |
| Subscribed | `1` | SUBSCRIBED - 使 LIST 命令列出已订阅的名称，而不是现有的邮箱。这通常是实际邮箱的子集。列表中也可能包含不存在的邮箱名称。无论如何，列表必须恰好包含所有匹配规范列表模式且已订阅的邮箱名称。此选项旨在补充 LSUB 命令。特别需要注意的是，此选项返回的邮箱属性与 LSUB 返回的属性相比的差异。后者返回的属性可能不反映邮箱名称的实际属性状态，并且 \NoSelect 属性具有第二种特殊含义（它表示该邮箱本身未订阅，但其子邮箱已订阅）。使用此处描述的 SUBSCRIBED 选择选项时，属性是准确且完整的，没有特殊含义。"LSUB" 与 "LIST (SUBSCRIBED)" 并不相同，一些服务器必须进行大量额外工作才能响应 "LIST (SUBSCRIBED)"。因此，客户端应继续使用 "LSUB"，除非它们特别需要 "LIST (SUBSCRIBED)" 提供的额外信息。此选项定义了一个新的邮箱属性，"\Subscribed"，表示邮箱名称已订阅。当指定 SUBSCRIBED 选择选项时，必须支持并准确计算 "\Subscribed" 属性。请注意，SUBSCRIBED 选择选项隐含了 SUBSCRIBED 返回选项（见下文）。 |
| Remote | `2` | REMOTE - 使 LIST 命令显示远程邮箱以及本地邮箱，如 [MBRef] 中所述。此选项旨在取代 RLIST 命令，并与 SUBSCRIBED 选择选项一起取代 RLSUB 命令。此选项定义了一个新的邮箱属性，"\Remote"，表示该邮箱是远程邮箱。当指定 REMOTE 选项时，必须准确计算 "\Remote" 属性。REMOTE 选择选项与其他选项没有交互。其作用是告诉服务器在远程邮箱上也应用其他选项（如果有），与本地邮箱一样。特别是，它不与 RECURSIVEMATCH 交互（见下文）。请求 (REMOTE RECURSIVEMATCH) 是无效的，因为 (RECURSIVEMATCH) 本身就是无效的。请求 (REMOTE RECURSIVEMATCH SUBSCRIBED) 表示请求所有已订阅的邮箱，包括本地和远程。 |
| RecursiveMatch | `4` | RECURSIVEMATCH - 此选项强制服务器返回不匹配其他选择选项但拥有匹配子邮箱的父邮箱信息。子项信息在 CHILDINFO 扩展数据项中返回。注意 1：要返回父邮箱，它仍必须匹配规范的 LIST 模式。注意 2：在返回 CHILDINFO 扩展数据项时，子邮箱是否匹配规范的 LIST 模式并不重要。RECURSIVEMATCH 选项不得作为唯一的选择选项出现（或仅与 REMOTE 同时出现），因为只有在同时使用其他选择选项时才有意义。服务器在这种情况下必须返回 BAD 标记响应。即使指定了 RECURSIVEMATCH 选项，客户端仍必须能够处理返回 CHILDINFO 扩展数据项但没有任何子邮箱满足后续 LIST 命令选择条件的情况，因为这些子邮箱可能在 LIST 响应发送后、客户端访问之前被删除或重命名。 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


