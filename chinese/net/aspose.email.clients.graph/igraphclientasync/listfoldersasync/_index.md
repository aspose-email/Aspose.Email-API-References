---
title: "IGraphClientAsync.ListFoldersAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步列出根文件夹中的文件夹"
type: docs
weight: 360
url: /zh/net/aspose.email.clients.graph/igraphclientasync/listfoldersasync/
---
## ListFoldersAsync(ODataQueryBuilder, CancellationToken) {#listfoldersasync}

异步列出根文件夹中的文件夹。

```csharp
public Task<FolderInfoCollection> ListFoldersAsync(ODataQueryBuilder queryBuilder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤文件夹的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

一个表示异步操作的任务。任务结果包含根文件夹的子文件夹列表。

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## ListFoldersAsync(string, ODataQueryBuilder, CancellationToken) {#listfoldersasync_1}

异步列出父文件夹中的文件夹。

```csharp
public Task<FolderInfoCollection> ListFoldersAsync(string id, 
    ODataQueryBuilder queryBuilder = null, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父文件夹 ID。 |
| queryBuilder | ODataQueryBuilder | 用于过滤文件夹的可选 OData 查询构建器。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

一个表示异步操作的任务。任务结果包含该文件夹的子文件夹列表。

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


