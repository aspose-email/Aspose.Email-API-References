---
title: "IGraphClient.ListMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。列出父文件夹中的 MessageInfo"
type: docs
weight: 460
url: /zh/net/aspose.email.clients.graph/igraphclient/listmessages/
---
## ListMessages(string, ODataQueryBuilder) {#listmessages_1}

列出父文件夹中的 MessageInfo。

```csharp
public MessageInfoCollection ListMessages(string id, ODataQueryBuilder queryBuilder = null)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父文件夹 ID |
| queryBuilder | ODataQueryBuilder | 用于过滤消息的可选 OData 查询构建器。 |

### 返回值

返回文件夹的 MessageInfo 列表

### 另请参见

* class [MessageInfoCollection](../../messageinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, PageInfo, MailQuery) {#listmessages}

列出父文件夹中的 MessageInfo。

```csharp
public GraphMessagePageInfo ListMessages(string id, PageInfo page, MailQuery query)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父文件夹 ID |
| 页面 | PageInfo | 页面信息 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示搜索查询 |

### 返回值

返回文件夹的 MessageInfo 列表

### 另请参见

* class [GraphMessagePageInfo](../../graphmessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


