---
title: "IGraphClientAsync.FetchCategoryAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步按 ID 获取 Outlook 类别"
type: docs
weight: 200
url: /zh/net/aspose.email.clients.graph/igraphclientasync/fetchcategoryasync/
---
## IGraphClientAsync.FetchCategoryAsync method

异步按 ID 获取 Outlook 类别。

```csharp
public Task<OutlookCategory> FetchCategoryAsync(string itemId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | 字符串 | 要获取的类别的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已获取的 [`OutlookCategory`](../../outlookcategory/)。

### 另请参见

* class [OutlookCategory](../../outlookcategory/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


