---
title: "IGraphClientAsync.ListCalendarItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出日历中的 MapiCalendar 项目"
type: docs
weight: 310
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listcalendaritemsasync/
---
## IGraphClientAsync.ListCalendarItemsAsync method

异步列出日历中的 MapiCalendar 项目。

```csharp
public Task<MapiCalendarCollection> ListCalendarItemsAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 日历 ID。 |
| queryBuilder | ODataQueryBuilder | 用于筛选日历的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含日历的 MapiCalendar 列表。

### 另请参见

* class [MapiCalendarCollection](../../../aspose.email.mapi/mapicalendarcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


