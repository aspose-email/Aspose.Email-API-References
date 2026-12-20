---
title: "IGraphClientAsync.ListMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出父文件夹中的 MessageInfo。"
type: docs
weight: 370
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listmessagesasync/
---
## ListMessagesAsync(string, ODataQueryBuilder, CancellationToken) {#listmessagesasync_1}

异步列出父文件夹中的 MessageInfo。

```csharp
public Task<MessageInfoCollection> ListMessagesAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父文件夹 ID。 |
| queryBuilder | ODataQueryBuilder | 用于过滤消息的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含该文件夹的 MessageInfo 列表。

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(string, PageInfo, MailQuery, CancellationToken) {#listmessagesasync}

异步在父文件夹中分页并查询列出 MessageInfo。

```csharp
public Task<GraphMessagePageInfo> ListMessagesAsync(string id, PageInfo page, MailQuery query, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父文件夹 ID。 |
| 页面 | PageInfo | 页面信息。 |
| 查询 | MailQuery | 表示搜索查询的 MailQuery。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含该文件夹的 MessageInfo 列表。

### 另请参见

* class [GraphMessagePageInfo](../../graphmessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


