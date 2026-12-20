---
title: "枚举 ImapStatusCode"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapStatusCode 枚举。表示状态响应"
type: docs
weight: 15310
url: /zh/net/aspose.email.clients.imap/imapstatuscode/
---
## ImapStatusCode enumeration

表示状态响应。

```csharp
[Flags]
public enum ImapStatusCode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `0` | 未定义 |
| Ok | `1` | OK 响应表示来自服务器的信息性消息。带标签时，它表示关联命令成功完成。人类可读的文本可能会作为信息消息呈现给用户。未带标签的形式表示仅信息性消息；信息的性质可能由响应代码指示。 |
| No | `2` | NO 响应表示来自服务器的操作错误消息。带标签时，它表示关联命令未成功完成。未带标签的形式表示警告；该命令仍可成功完成。人类可读的文本描述了该情况。 |
| Bad | `4` | BAD 响应表示来自服务器的错误消息。带标签时，它报告客户端命令的协议级错误；标签指示导致错误的命令。未带标签的形式表示协议级错误，无法确定关联的命令；它也可能表示内部服务器故障。人类可读的文本描述了该情况。 |
| Preauth | `8` | PREAUTH 响应始终未带标签，是连接启动时三种可能的问候之一。它表示连接已通过外部方式完成身份验证，因此无需 LOGIN 命令。 |
| Bye | `10` | BYE 响应始终未带标签，表示服务器即将关闭连接。人类可读的文本可能由客户端在状态报告中显示给用户。作为正常 LOGOUT 流程的一部分出现的 BYE（第一种情况）与因故障出现的 BYE（其余三种情况）的区别在于，故障情况下连接会立即关闭。 |
| Alert | `20` | 人类可读的文本包含必须以引起用户注意的方式呈现给用户的特殊警报。 |
| BadCharset | `40` | 可选地后跟一个括号括起的字符集列表。SEARCH 失败，因为给定的字符集不受此实现支持。 |
| Capability | `80` | 后跟一个功能列表。 |
| Parse | `100` | 人类可读的文本表示在解析邮箱中消息的 [RFC-2822] 标头或 [MIME-IMB] 标头时出现错误。 |
| PermanentFlags | `200` | 后跟一个括号括起的标志列表，指示客户端可以永久更改的已知标志。 |
| ReadOnly | `400` | 邮箱已以只读方式选择。 |
| ReadWrite | `800` | 邮箱已以读写方式选择。 |
| TryCreate | `1000` | APPEND 或 COPY 尝试失败，因为目标邮箱不存在。 |
| UIDNext | `2000` | 指示下一个唯一标识符值。 |
| UIDValidity | `4000` | 指示唯一标识符有效性值。 |
| Unseen | `8000` | 指示第一个未设置 \Seen 标志的消息编号。 |
| Unsolicited | `10000` | 未标记的状态响应。 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


