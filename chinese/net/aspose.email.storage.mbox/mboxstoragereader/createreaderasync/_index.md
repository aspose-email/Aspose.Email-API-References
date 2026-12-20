---
title: "MboxStorageReader.CreateReaderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MboxStorageReader 方法。创建读取器实例"
type: docs
weight: 170
url: /zh/net/aspose.email.storage.mbox/mboxstoragereader/createreaderasync/
---
## CreateReaderAsync(string, MboxLoadOptions, CancellationToken) {#createreaderasync_1}

创建读取器的实例。

```csharp
public static Task<MboxStorageReader> CreateReaderAsync(string fileName, MboxLoadOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的完整名称。 |
| options | MboxLoadOptions | 加载 Mbox 存储时的附加选项[`MboxLoadOptions`](../../mboxloadoptions/)。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException |  |

### 另请参见

* class [MboxLoadOptions](../../mboxloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## CreateReaderAsync(Stream, MboxLoadOptions, CancellationToken) {#createreaderasync}

创建读取器的实例。

```csharp
public static Task<MboxStorageReader> CreateReaderAsync(Stream stream, MboxLoadOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 该流。 |
| options | MboxLoadOptions | 加载 Mbox 存储时的附加选项[`MboxLoadOptions`](../../mboxloadoptions/)。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

读取 [`MboxStorageReader`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException |  |

### 另请参见

* class [MboxLoadOptions](../../mboxloadoptions/)
* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


