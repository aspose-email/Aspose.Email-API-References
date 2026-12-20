---
title: "枚举 SortingKey"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.SortingKey 枚举。SORT 命令的排序准则。查看更多 https//tools.ietf.org/html/rfc5256"
type: docs
weight: 15530
url: /zh/net/aspose.email.clients.imap/sortingkey/
---
## SortingKey enumeration

“SORT” 命令的排序准则 更多信息请参见: https://tools.ietf.org/html/rfc5256

```csharp
[Flags]
public enum SortingKey
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Arrival | `1` | 按消息的内部日期和时间。此与 SEARCH 中的 ON 条件不同，后者仅使用内部日期。 |
| Cc | `2` | 按第一个 “cc” 地址。 |
| Date | `4` | 按发送日期和时间。 |
| From | `8` | 按第一个 “From” 地址。 |
| Size | `10` | 按消息的字节大小。 |
| Subject | `20` | 按主题 |
| To | `40` | 按第一个 “To” 地址。 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


