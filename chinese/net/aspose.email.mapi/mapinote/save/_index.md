---
title: "MapiNote.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiNote 方法。将便签保存到指定格式的流中。仅支持 MSG"
type: docs
weight: 100
url: /zh/net/aspose.email.mapi/mapinote/save/
---
## Save(Stream, NoteSaveFormat) {#save_1}

以指定格式将便笺保存到流中。仅支持 MSG。

```csharp
public void Save(Stream stream, NoteSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveFormat | NoteSaveFormat | 格式。 |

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

## Save(string, NoteSaveFormat) {#save_3}

以指定格式将便笺保存到文件中。仅支持 MSG。

```csharp
public void Save(string filePath, NoteSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |
| saveFormat | NoteSaveFormat | 格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| NotSupportedException | *saveFormat* 不受支持。 |

### 另请参见

* enum [NoteSaveFormat](../../notesaveformat/)
* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_2}

将此 [`MapiNote`](../) 保存到指定文件。

```csharp
public void Save(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 文件名。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |

### 另请参见

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

将此 [`MapiNote`](../) 保存到指定流。

```csharp
public void Save(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要保存到的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [MapiNote](../)
* namespace [Aspose.Email.Mapi](../../mapinote/)
* assembly [Aspose.Email](../../../)


