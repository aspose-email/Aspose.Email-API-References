---
title: "ImapStatusCode"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 530
url: /zh/python-net/aspose.email.clients.imap/imapstatuscode/
---

## ImapStatusCode enumeration

表示状态响应。

## Members
| 成员名称 | 描述 |
| :- | :- |
| NOT_DEFINED | 未定义 |
| 成功 | OK 响应表示来自服务器的信息性消息。<br/>            当带标签时，表示关联命令已成功完成。<br/>            人类可读的文本可能会作为信息性消息呈现给用户。<br/>            未标记的形式表示仅信息性消息；信息的性质可能由响应代码指示。 |
| NO | NO 响应表示来自服务器的操作错误消息。<br/>            当带标签时，表示关联命令未成功完成。<br/>            未标记的形式表示警告；该命令仍可成功完成。<br/>            人类可读的文本描述了该情况。 |
| BAD | BAD 响应表示来自服务器的错误消息。<br/>            当带标签时，它报告客户端命令中的协议级错误；<br/>            标签指示导致错误的命令。<br/>            未标记的形式表示无法确定关联命令的协议级错误；<br/>            它也可能表示内部服务器故障。<br/>            人类可读的文本描述了该情况。 |
| PREAUTH | PREAUTH 响应始终未标记，并且是连接启动时三种可能的问候之一。  <br/>            它表示连接已经通过外部方式完成身份验证，因此不需要 LOGIN 命令。 |
| BYE | BYE 响应始终未标记，并指示服务器即将关闭连接。  <br/>            人类可读的文本可能会由客户端在状态报告中显示给用户。  <br/>            作为正常 LOGOUT 序列一部分出现的 BYE（第一种情况）与因故障而出现的 BYE（其余三种情况）之间的区别在于，故障情况下连接会立即关闭。 |
| ALERT | 人类可读的文本包含一个必须以引起用户注意的方式向用户呈现的特殊警报。 <br/>             |
| BAD_CHARSET | 可选地后跟一个括号括起的字符集列表。 <br/>            SEARCH 失败，因为给定的字符集不受此实现支持。 |
| CAPABILITY | 后跟一个功能列表。 |
| PARSE | 人类可读的文本表示在解析<br/>            [RFC-2822] 头部或 [MIME-IMB] 头部时出现错误，位于邮箱中的消息。 |
| PERMANENT_FLAGS | 后跟一个括号括起的标志列表，指示已知标志中哪些可以被客户端永久更改。 |
| READ_ONLY | 邮箱已以只读方式选择。 |
| READ_WRITE | 邮箱已以读写方式选择。 |
| TRY_CREATE | APPEND 或 COPY 尝试失败 <br/>            因为目标邮箱不存在。 |
| UID_NEXT | 指示下一个唯一标识符的值。 |
| UID_VALIDITY | 指示唯一标识符的有效性值。 |
| UNSEEN | 指示未设置 \Seen 标志的第一条消息的编号。 |
| 未请求的 | 未标记的状态响应。 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

