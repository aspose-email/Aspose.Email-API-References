---
title: "IGraphClientAsync.CreateCalendarItemAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步在指定日历中创建 MapiCalendar。"
type: docs
weight: 50
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createcalendaritemasync/
---
## IGraphClientAsync.CreateCalendarItemAsync method

异步在指定的日历中创建 MapiCalendar。

```csharp
public Task<MapiCalendar> CreateCalendarItemAsync(string calId, MapiCalendar mapiCalendar, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calId | 字符串 | 日历 ID。 |
| mapiCalendar | MapiCalendar | 要创建的 MapiCalendar。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 MapiCalendar。

### 另请参见

* class [MapiCalendar](../../../aspose.email.mapi/mapicalendar/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


