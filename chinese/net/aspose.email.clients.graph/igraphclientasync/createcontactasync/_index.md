---
title: "IGraphClientAsync.CreateContactAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步在指定文件夹中创建联系人"
type: docs
weight: 70
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createcontactasync/
---
## IGraphClientAsync.CreateContactAsync method

异步在指定的文件夹中创建联系人。

```csharp
public Task<MapiContact> CreateContactAsync(string folderId, MapiContact contact, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | 字符串 | 将在其中创建联系人的文件夹 ID。 |
| contact | MapiContact | 要创建的 [`MapiContact`](../../../aspose.email.mapi/mapicontact/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`MapiContact`](../../../aspose.email.mapi/mapicontact/)。

### 另请参见

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


