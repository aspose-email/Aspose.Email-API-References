---
title: "类 FreebusyQuery"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.FreebusyQuery 类。请求一组日历的空闲/忙碌信息"
type: docs
weight: 14360
url: /zh/net/aspose.email.clients.google/freebusyquery/
---
## FreebusyQuery class

请求一组日历的空闲/忙碌信息。

```csharp
public class FreebusyQuery
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FreebusyQuery](freebusyquery/#constructor)() | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery](freebusyquery/#constructor_1)(DateTime, DateTime, IEnumerable&lt;string&gt;) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery](freebusyquery/#constructor_6)(DateTime, DateTime, params string[]) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery](freebusyquery/#constructor_2)(DateTime, DateTime, string, IEnumerable&lt;string&gt;) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery](freebusyquery/#constructor_5)(DateTime, DateTime, string, params string[]) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery](freebusyquery/#constructor_3)(DateTime, DateTime, string, int?, int?, IEnumerable&lt;string&gt;) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery](freebusyquery/#constructor_4)(DateTime, DateTime, string, int?, int?, params string[]) | 初始化 FreebusyQuery 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CalendarExpansionMax](../../aspose.email.clients.google/freebusyquery/calendarexpansionmax/) { get; set; } | 要提供 FreeBusy 信息的日历的最大数量。可选。 |
| [GroupExpansionMax](../../aspose.email.clients.google/freebusyquery/groupexpansionmax/) { get; set; } | 单个组可提供的日历标识符的最大数量。可选。如果组的成员数量超过此值，将返回错误。 |
| [Items](../../aspose.email.clients.google/freebusyquery/items/) { get; } | 要查询的日历和/或组的列表。包含日历或组的标识符。 |
| [TimeMax](../../aspose.email.clients.google/freebusyquery/timemax/) { get; set; } | 查询区间的结束时间。 |
| [TimeMin](../../aspose.email.clients.google/freebusyquery/timemin/) { get; set; } | 查询区间的开始时间。 |
| [TimeZone](../../aspose.email.clients.google/freebusyquery/timezone/) { get; set; } | 响应中使用的时区。可选。默认是 UTC。 |

### 另请参见

* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


