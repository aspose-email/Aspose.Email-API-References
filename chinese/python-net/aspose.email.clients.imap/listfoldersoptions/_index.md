---
title: "ListFoldersOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 540
url: /zh/python-net/aspose.email.clients.imap/listfoldersoptions/
---

## ListFoldersOptions enumeration

文件夹列表选择选项 <br/>            请注意，仅当服务器支持 RFC 5258 "IMAP LIST 命令扩展"时才支持此选项<br/>            更多详情请参见 https://tools.ietf.org/html/rfc5258

## Members
| 成员名称 | 描述 |
| :- | :- |
| 无 | 未定义 |
| SUBSCRIBED | SUBSCRIBED -  导致 LIST 命令列出已订阅的名称，<br/>            而不是现有的邮箱。  <br/>            这通常是实际邮箱的子集。  <br/>            该列表也可能包含不存在的邮箱名称。  <br/>            无论如何，列表必须恰好包含所有匹配规范 LIST 模式且已订阅的邮箱名称。  <br/>            此选项旨在补充 LSUB 命令。  <br/>            特别需要注意的是此选项返回的邮箱属性，与 LSUB 返回的属性相比。  <br/>            对于后者，返回的属性可能未反映邮箱名称的实际属性状态，<br/>            并且 \\NoSelect 属性具有第二种特殊含义（它表示该邮箱本身未订阅，但其子邮箱已订阅）。  <br/>            使用此处描述的 SUBSCRIBED 选择选项时，属性是准确且完整的，没有特殊含义。  <br/>            因此，\"LSUB\" 与 \"LIST (SUBSCRIBED)\" 并不相同，某些服务器必须进行大量额外工作才能响应 \"LIST (SUBSCRIBED)\"。  <br/>            鉴于此，客户端应继续使用 \"LSUB\"，除非它们特别需要 \"LIST (SUBSCRIBED)\" 提供的额外信息。<br/>            此选项定义了一个新的邮箱属性，\"\\Subscribed\"，表示该邮箱名称已订阅。<br/>            当指定 SUBSCRIBED 选择选项时，必须支持并准确计算 \"\\Subscribed\" 属性。<br/>            请注意，SUBSCRIBED 选择选项隐含了 SUBSCRIBED 返回选项（见下文）。 |
| REMOTE | REMOTE -  导致 LIST 命令显示远程邮箱以及本地邮箱，如 [MBRef] 所述。  <br/>            此选项旨在取代 RLIST 命令，并与 SUBSCRIBED 选择选项一起取代 RLSUB 命令。<br/>            此选项定义了一个新的邮箱属性，"\\Remote"，表示该邮箱是远程邮箱。<br/>            当指定 REMOTE 选项时，必须准确计算 "\\Remote" 属性。<br/>            REMOTE 选择选项与其他选项没有交互。<br/>            它的作用是告诉服务器在远程邮箱上也应用其他选项（如果有），以及本地邮箱。  <br/>            特别是，它与 RECURSIVEMATCH 没有交互（见下文）。 <br/>            请求 (REMOTE RECURSIVEMATCH) 是无效的，因为请求 (RECURSIVEMATCH) 本身就是无效的。  <br/>            请求 (REMOTE RECURSIVEMATCH SUBSCRIBED) 表示请求所有已订阅的邮箱，包括本地和远程。 |
| RECURSIVE_MATCH | RECURSIVEMATCH -  此选项强制服务器返回不匹配其他选择选项但拥有匹配子邮箱的父邮箱信息。  <br/>            子项信息在 CHILDINFO 扩展数据项中返回。  <br/>            注 1：要返回父邮箱，它仍必须匹配规范 LIST 模式。<br/>            注 2：返回 CHILDINFO 扩展数据项时，子邮箱是否匹配规范 LIST 模式并不重要。  <br/>            RECURSIVEMATCH 选项不得作为唯一的选择选项出现（或仅与 REMOTE 同时出现），因为只有在同时使用其他选择选项时才有意义。  <br/>            在这种情况下，服务器必须返回 BAD 标记响应。 <br/>            注意，即使指定了 RECURSIVEMATCH 选项，<br/>            客户端仍必须能够处理返回 CHILDINFO 扩展数据项但没有子邮箱的情况，<br/>            这些子邮箱未满足后续 LIST 命令的选择条件，<br/>            因为它们可能在 LIST 响应发送后、客户端有机会访问之前被删除/重命名。 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

