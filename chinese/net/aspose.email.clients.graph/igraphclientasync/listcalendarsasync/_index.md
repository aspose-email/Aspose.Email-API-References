---
title: "IGraphClientAsync.ListCalendarsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出 CalendarInfo 项目。"
type: docs
weight: 320
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listcalendarsasync/
---
## IGraphClientAsync.ListCalendarsAsync method

异步列出 CalendarInfo 项目。

```csharp
public Task<CalendarInfoCollection> ListCalendarsAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于筛选日历的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 CalendarInfo 列表。

### 另请参见

* class [CalendarInfoCollection](../../calendarinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


