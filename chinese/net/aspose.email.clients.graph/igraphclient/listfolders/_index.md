---
title: "IGraphClient.ListFolders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。列出父文件夹中的文件夹，这些文件夹在普通邮件客户端（如收件箱）中显示"
type: docs
weight: 450
url: /zh/net/aspose.email.clients.graph/igraphclient/listfolders/
---
## ListFolders(ODataQueryBuilder) {#listfolders}

列出父文件夹中的文件夹，这些文件夹在普通邮件客户端中显示，例如收件箱。

```csharp
public FolderInfoCollection ListFolders(ODataQueryBuilder queryBuilder = null)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | 用于过滤文件夹的可选 OData 查询构建器。 |

### 返回值

返回根文件夹的子文件夹列表

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## ListFolders(string, ODataQueryBuilder) {#listfolders_1}

列出父文件夹中的文件夹，这些文件夹在普通邮件客户端中显示，例如收件箱。

```csharp
public FolderInfoCollection ListFolders(string id, ODataQueryBuilder queryBuilder = null)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 父文件夹 ID |
| queryBuilder | ODataQueryBuilder | 用于过滤文件夹的可选 OData 查询构建器。 |

### 返回值

返回根文件夹的子文件夹列表

### 另请参见

* class [FolderInfoCollection](../../folderinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


