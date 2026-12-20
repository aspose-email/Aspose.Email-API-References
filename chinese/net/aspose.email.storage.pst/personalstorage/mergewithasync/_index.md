---
title: "PersonalStorage.MergeWithAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。异步地将一个或多个其他 PST 文件合并到此 PST 中。"
type: docs
weight: 340
url: /zh/net/aspose.email.storage.pst/personalstorage/mergewithasync/
---
## MergeWithAsync(string[], CancellationToken) {#mergewithasync_1}

异步合并一个或多个其他 PST 文件到此 PST。

```csharp
public Task MergeWithAsync(string[] sourceFileNames, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFileNames | String[] | 要合并的 PST 文件的路径。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *sourceFileNames* 为 `null`。 |
| ArgumentException | *sourceFileNames* 的一个元素为 `null` 或为空。 |

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## MergeWithAsync(Stream[], CancellationToken) {#mergewithasync}

异步合并一个或多个其他 PST 流到此 PST。

```csharp
public Task MergeWithAsync(Stream[] sourceStreams, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceStreams | Stream[] | 要合并的 PST 数据流。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *sourceStreams* 为 `null`。 |
| ArgumentException | *sourceStreams* 的一个元素为 `null`。 |

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


