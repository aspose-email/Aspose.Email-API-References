---
title: "IGraphClientAsync.ListRulesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出收件箱规则。"
type: docs
weight: 410
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listrulesasync/
---
## IGraphClientAsync.ListRulesAsync method

异步列出收件箱规则。

```csharp
public Task<List<InboxRule>> ListRulesAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤规则的可选 OData 查询生成器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含[`InboxRule`](../../../aspose.email.clients.exchange/inboxrule/)的列表。

### 另请参见

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


