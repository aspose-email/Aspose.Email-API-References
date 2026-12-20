---
title: "IGraphClientAsync.ListContactsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出父文件夹中的 MapiContact"
type: docs
weight: 350
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listcontactsasync/
---
## IGraphClientAsync.ListContactsAsync method

异步列出父文件夹中的 MapiContact。

```csharp
public Task<MapiContactCollection> ListContactsAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父文件夹 ID。 |
| queryBuilder | ODataQueryBuilder | 用于过滤联系人的可选 OData 查询生成器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含该文件夹的 MapiContact 列表。

### 另请参见

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


