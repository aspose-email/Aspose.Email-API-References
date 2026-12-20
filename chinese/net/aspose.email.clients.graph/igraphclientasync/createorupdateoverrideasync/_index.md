---
title: "IGraphClientAsync.CreateOrUpdateOverrideAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步为发件人创建或更新分类覆盖"
type: docs
weight: 110
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createorupdateoverrideasync/
---
## CreateOrUpdateOverrideAsync(MailAddress, ClassificationType, CancellationToken) {#createorupdateoverrideasync_1}

异步为发送者创建或更新分类覆盖。

```csharp
public Task<ClassificationOverride> CreateOrUpdateOverrideAsync(MailAddress sender, 
    ClassificationType classifyAs, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | MailAddress | 发件人的 [`MailAddress`](../../../aspose.email/mailaddress/)。 |
| classifyAs | ClassificationType | 分类类型。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建或更新的 [`ClassificationOverride`](../../classificationoverride/)。

### 另请参见

* class [ClassificationOverride](../../classificationoverride/)
* class [MailAddress](../../../aspose.email/mailaddress/)
* enum [ClassificationType](../../classificationtype/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateOrUpdateOverrideAsync(ClassificationOverride, CancellationToken) {#createorupdateoverrideasync}

异步创建或更新分类覆盖。

```csharp
public Task<ClassificationOverride> CreateOrUpdateOverrideAsync(
    ClassificationOverride classificationOverride, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| classificationOverride | ClassificationOverride | 要创建或更新的 [`ClassificationOverride`](../../classificationoverride/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建或更新的 [`ClassificationOverride`](../../classificationoverride/)。

### 另请参见

* class [ClassificationOverride](../../classificationoverride/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


