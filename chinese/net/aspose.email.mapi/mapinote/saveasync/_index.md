---
title: "MapiNote.SaveAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiNote 方法。异步地使用指定格式将此 MapiNote 保存到给定流。支持的保存格式为 MSG。"
type: docs
weight: 110
url: /zh/net/aspose.email.mapi/mapinote/saveasync/
---
## SaveAsync(Stream, NoteSaveFormat, CancellationToken) {#saveasync}

异步地使用指定格式将此 [`MapiNote`](../) 保存到给定流。支持的保存格式为 MSG。

```csharp
public Task SaveAsync(Stream stream, NoteSaveFormat saveFormat, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要保存到的流。 |
| saveFormat | NoteSaveFormat | 保存格式。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |
| NotSupportedException | 不支持指定的格式。 |

### 另请参见

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, NoteSaveFormat, CancellationToken) {#saveasync_1}

异步地使用指定格式将此 [`MapiNote`](../) 保存到文件中。支持的保存格式为 MSG。

```csharp
public Task SaveAsync(string filePath, NoteSaveFormat saveFormat, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 文件名。 |
| saveFormat | NoteSaveFormat | 保存格式。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| NotSupportedException | 某些保存选项不受支持 |

### 另请参见

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


