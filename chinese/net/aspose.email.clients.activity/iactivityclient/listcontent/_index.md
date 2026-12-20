---
title: "IActivityClient.ListContent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IActivityClient 方法。此操作列出当前可检索的、针对指定内容类型的内容。该内容是从多个数据中心的多台服务器收集的操作和事件的聚合。内容将按照聚合可用的顺序列出，但聚合内的事件和操作不保证是顺序的。默认情况下，如果省略 startTime 和 endTime，则返回最近 24 小时内可用的内容。"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.activity/iactivityclient/listcontent/
---
## ListContent(string) {#listcontent}

此操作列出指定内容类型当前可检索的内容。该内容是从多个数据中心的多个服务器收集的操作和事件的聚合。内容将按照聚合可用的顺序列出，但聚合内的事件和操作不保证是顺序的。默认情况下，如果省略 startTime 和 endTime，则返回最近 24 小时内可用的内容。

```csharp
public ContentInfo[] ListContent(string contentType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contentType | 字符串 | 指示内容类型。 |

### 返回值

可用的活动信息列表

### 另请参见

* class [ContentInfo](../../contentinfo/)
* interface [IActivityClient](../)
* namespace [Aspose.Email.Clients.Activity](../../iactivityclient/)
* assembly [Aspose.Email](../../../)

---

## ListContent(string, DateTime?, DateTime?) {#listcontent_1}

此操作列出指定内容类型当前可检索的内容。该内容是从多个数据中心的多个服务器收集的操作和事件的聚合。内容将按照聚合可用的顺序列出，但聚合内的事件和操作不保证是顺序的。

```csharp
public ContentInfo[] ListContent(string contentType, DateTime? startTime, DateTime? endTime)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contentType | 字符串 | 指示内容类型。 |
| startTime | Nullable`1 | 可选的日期时间（UTC），指示要返回的内容的时间范围，基于内容可用的时间。时间范围对 startTime 为闭区间（startTime 小于或等于 contentCreated），以便可以使用不重叠、递增的时间间隔对可用内容进行分页。必须同时指定 startTime 和 endTime（或同时省略）。时间范围不得超过 24 小时，且起始时间不能早于过去 7 天。 |
| endTime | Nullable`1 | 可选的日期时间（UTC），指示要返回的内容的时间范围，基于内容可用的时间。时间范围对 endTime 为开区间（contentCreated 小于 endTime），以便可以使用不重叠、递增的时间间隔对可用内容进行分页。必须同时指定 startTime 和 endTime（或同时省略）。时间范围不得超过 24 小时，且起始时间不能早于过去 7 天。 |

### 返回值

可用的活动信息列表

### 另请参见

* class [ContentInfo](../../contentinfo/)
* interface [IActivityClient](../)
* namespace [Aspose.Email.Clients.Activity](../../iactivityclient/)
* assembly [Aspose.Email](../../../)


