---
title: "类 ImapMessageFlags"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapMessageFlags 类。表示与消息关联的标志"
type: docs
weight: 15170
url: /zh/net/aspose.email.clients.imap/imapmessageflags/
---
## ImapMessageFlags class

表示与该消息关联的标志。

```csharp
public class ImapMessageFlags : IEquatable<ImapMessageFlags>
```

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Answered](../../aspose.email.clients.imap/imapmessageflags/answered/) { get; } | 消息已被回复。 |
| static [Deleted](../../aspose.email.clients.imap/imapmessageflags/deleted/) { get; } | 消息已被标记为“已删除”，将在后续 EXPUNGE 时移除。 |
| static [Draft](../../aspose.email.clients.imap/imapmessageflags/draft/) { get; } | 消息已标记为草稿。 |
| static [Empty](../../aspose.email.clients.imap/imapmessageflags/empty/) { get; } | 标志未设置 |
| static [Flagged](../../aspose.email.clients.imap/imapmessageflags/flagged/) { get; } | 消息已被标记为“已标记”，需要紧急/特殊关注。 |
| static [IsRead](../../aspose.email.clients.imap/imapmessageflags/isread/) { get; } | 消息已被阅读。 |
| static [Recent](../../aspose.email.clients.imap/imapmessageflags/recent/) { get; } | 消息已“最近”到达此邮箱。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [BitwiseAnd](../../aspose.email.clients.imap/imapmessageflags/bitwiseand/)(ImapMessageFlags, ImapMessageFlags) | 实现了运算符 &amp;。 |
| static [BitwiseOr](../../aspose.email.clients.imap/imapmessageflags/bitwiseor/#bitwiseor)(ImapMessageFlags, ImapMessageFlags) | 实现运算符 &#x7C;。 |
| static [BitwiseOr](../../aspose.email.clients.imap/imapmessageflags/bitwiseor/#bitwiseor_1)(ImapMessageFlags, string) | 实现运算符 &#x7C;。 |
| static [BitwiseOr](../../aspose.email.clients.imap/imapmessageflags/bitwiseor/#bitwiseor_2)(string, ImapMessageFlags) | 实现运算符 &#x7C;。 |
| static [Keyword](../../aspose.email.clients.imap/imapmessageflags/keyword/)(string) | 消息已被自定义标志标记。 |
| virtual [Equals](../../aspose.email.clients.imap/imapmessageflags/equals/#equals)(ImapMessageFlags) | 确定指定的对象是否等于当前对象。 |
| override [Equals](../../aspose.email.clients.imap/imapmessageflags/equals/#equals_1)(object) | 确定指定的 Object 是否等于此实例。 |
| override [GetHashCode](../../aspose.email.clients.imap/imapmessageflags/gethashcode/)() | 返回此实例的哈希码。 |
| [HasFlag](../../aspose.email.clients.imap/imapmessageflags/hasflag/)(ImapMessageFlags) | 如果 "who" 包含 "flag" 则返回 true |
| [IsEmpty](../../aspose.email.clients.imap/imapmessageflags/isempty/)() | 确定此实例是否为空。 |
| [Split](../../aspose.email.clients.imap/imapmessageflags/split/)() | 拆分为数组。 |
| override [ToString](../../aspose.email.clients.imap/imapmessageflags/tostring/)() | 返回表示此实例的字符串。 |
| [operator &amp;](../../aspose.email.clients.imap/imapmessageflags/op_bitwiseand/) | 实现了运算符 &amp;。 |
| [operator &#x7C;](../../aspose.email.clients.imap/imapmessageflags/op_bitwiseor/#op_bitwiseor) | 实现运算符 &#x7C;。（3 个运算符） |
| [operator ==](../../aspose.email.clients.imap/imapmessageflags/op_equality/) | 实现运算符 ==。 |
| [implicit operator](../../aspose.email.clients.imap/imapmessageflags/op_implicit/) | 执行从 Int64 到 `ImapMessageFlags` 的隐式转换。 |
| [operator !=](../../aspose.email.clients.imap/imapmessageflags/op_inequality/) | 实现运算符 !=。 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


