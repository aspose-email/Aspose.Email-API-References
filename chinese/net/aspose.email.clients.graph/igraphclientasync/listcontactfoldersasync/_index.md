---
title: "IGraphClientAsync.ListContactFoldersAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步获取根联系人文件夹下的子文件夹集合"
type: docs
weight: 340
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listcontactfoldersasync/
---
## IGraphClientAsync.ListContactFoldersAsync method

异步获取根联系人文件夹下的子文件夹集合。

```csharp
public Task<FolderInfoCollection> ListContactFoldersAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤联系人文件夹的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含根联系人文件夹的子文件夹列表。

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


