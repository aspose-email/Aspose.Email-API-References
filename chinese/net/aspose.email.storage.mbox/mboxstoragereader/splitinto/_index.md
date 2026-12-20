---
title: "MboxStorageReader.SplitInto"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MboxStorageReader 方法。将 mbox 存储拆分为较小的部分。"
type: docs
weight: 150
url: /zh/net/aspose.email.storage.mbox/mboxstoragereader/splitinto/
---
## SplitInto(long, string) {#splitinto_2}

将 mbox 存储拆分为更小的部分。

```csharp
public void SplitInto(long chunkSize, string outputPath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | Int64 | 块的近似大小（字节）。 |
| outputPath | 字符串 | 创建块的文件夹路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 当路径参数为 null 或为空时抛出。 |

### 另请参见

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(long, string, string) {#splitinto_3}

```csharp
public void SplitInto(long chunkSize, string outputPath, string partFileNamePrefix)
```

### 另请参见

* class [MboxStorageReader](../)
* namespace [Aspose.Email.Storage.Mbox](../../mboxstoragereader/)
* assembly [Aspose.Email](../../../)


