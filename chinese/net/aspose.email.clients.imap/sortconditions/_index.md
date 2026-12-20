---
title: "类 SortConditions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.SortConditions 类。提供 SORT 扩展的搜索条件。兼容在 https//tools.ietf.org/html/rfc5256 中描述的 SORT IMAP 扩展。"
type: docs
weight: 15520
url: /zh/net/aspose.email.clients.imap/sortconditions/
---
## SortConditions class

提供 SORT 扩展的搜索条件。兼容在 https://tools.ietf.org/html/rfc5256 中描述的 SORT IMAP 扩展。

```csharp
public sealed class SortConditions : BaseSearchConditions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SortConditions](sortconditions/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Charset](../../aspose.email.clients.imap/basesearchconditions/charset/) { get; set; } | 获取或设置字符集。指示出现在搜索条件中的字符串的字符集。 |
| [ReverseBy](../../aspose.email.clients.imap/sortconditions/reverseby/) { get; set; } | 获取或设置逆向排序条件。后跟另一个排序条件时，效果与该条件相同，但顺序相反（降序）。注意：REVERSE 只会逆转单个条件，并且不会影响隐式的 \"sequence number\" 排序条件，即使所有其他条件相同。因此，REVERSE SUBJECT 的排序并不等同于对 SUBJECT 排序的逆向顺序。可以通过使用额外的条件来避免这种情况，例如 SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。一般而言，如果客户端具备 \"reverse current ordering\" 命令，最好（且更快）在客户端逆转结果，而不是发起新的 SORT。 |
| [Since](../../aspose.email.clients.imap/basesearchconditions/since/) { get; set; } | 获取或设置搜索条件匹配的起始消息日期。 |
| [SortBy](../../aspose.email.clients.imap/sortconditions/sortby/) { get; set; } | 获取或设置排序条件 |
| [Text](../../aspose.email.clients.imap/basesearchconditions/text/) { get; set; } | 获取或设置主题文本。 |
| [UseUId](../../aspose.email.clients.imap/basesearchconditions/useuid/) { get; set; } | 获取或设置一个值，指示搜索方法返回消息的序列号还是 UID。 |

### 另请参见

* class [BaseSearchConditions](../basesearchconditions/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


