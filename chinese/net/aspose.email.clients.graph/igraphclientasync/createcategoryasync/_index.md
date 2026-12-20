---
title: "IGraphClientAsync.CreateCategoryAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步创建新的 Outlook 类别"
type: docs
weight: 60
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createcategoryasync/
---
## IGraphClientAsync.CreateCategoryAsync method

异步创建新的 Outlook 类别。

```csharp
public Task<OutlookCategory> CreateCategoryAsync(string displayName, CategoryPreset preset, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| displayName | 字符串 | 类别的显示名称。 |
| preset | CategoryPreset | 类别预设。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`OutlookCategory`](../../outlookcategory/)。

### 另请参见

* class [OutlookCategory](../../outlookcategory/)
* enum [CategoryPreset](../../categorypreset/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


