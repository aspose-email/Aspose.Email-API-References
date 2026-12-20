---
title: "MboxStorageReader.SplitIntoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MboxStorageReader 方法。将 mbox 存储拆分为较小的部分。"
type: docs
weight: 160
url: /zh/net/aspose.email.storage.mbox/mboxstoragereader/splitintoasync/
---
## SplitIntoAsync(long, string, string, CancellationToken) {#splitintoasync}

将 mbox 存储拆分为更小的部分。

```csharp
public Task SplitIntoAsync(long chunkSize, string outputPath, string partFileNamePrefix, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | Int64 | 块的近似大小（字节）。 |
| outputPath | 字符串 | 创建块的文件夹路径。 |
| partFileNamePrefix | 字符串 |  |
| 令牌 | CancellationToken | 一个 CancellationToken，允许对该操作进行可能的取消。 |

### 返回值

Task 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 当路径参数为 null 或为空时抛出。 |

### 另请参见

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## SplitIntoAsync(long, string, CancellationToken) {#splitintoasync_1}

将 mbox 存储拆分为更小的部分。

```csharp
public Task SplitIntoAsync(long chunkSize, string outputPath, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | Int64 | 块的近似大小（字节）。 |
| outputPath | 字符串 | 创建块的文件夹路径。 |
| 令牌 | CancellationToken | 一个 CancellationToken，允许对该操作进行可能的取消。 |

### 返回值

Task 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 当路径参数为 null 或为空时抛出。 |

### 另请参见

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


