---
title: "IGraphClientAsync.CreateFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步创建新文件夹"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createfolderasync/
---
## CreateFolderAsync(string, CancellationToken) {#createfolderasync_1}

异步创建一个新文件夹。

```csharp
public Task<FolderInfo> CreateFolderAsync(string folderName, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | 字符串 | 文件夹名称。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的文件夹。

### 另请参见

* class [FolderInfo](../../folderinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateFolderAsync(string, string, CancellationToken) {#createfolderasync}

异步在父文件夹下创建一个新文件夹。

```csharp
public Task<FolderInfo> CreateFolderAsync(string parentFolderId, string folderName, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderId | 字符串 | 父文件夹 ID。 |
| folderName | 字符串 | 文件夹名称。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的文件夹。

### 另请参见

* class [FolderInfo](../../folderinfo/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


