---
title: "MapiTask.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiTask 方法。将任务保存到指定格式的流中。仅支持 MSG。"
type: docs
weight: 250
url: /zh/net/aspose.email.mapi/mapitask/save/
---
## Save(Stream, TaskSaveFormat) {#save_1}

以指定格式将任务保存到流中。仅支持 MSG。

```csharp
public void Save(Stream stream, TaskSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveFormat | TaskSaveFormat | 格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |
| NotSupportedException | *saveFormat* 不是 `Msg`。 |

### 另请参见

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Save(string, TaskSaveFormat) {#save_3}

以指定格式将任务保存到文件中。仅支持 MSG。

```csharp
public void Save(string filePath, TaskSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |
| saveFormat | TaskSaveFormat | 格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| NotSupportedException | *saveFormat* 不是 `Msg`。 |

### 另请参见

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_2}

将此 [`MapiTask`](../) 保存到给定的文件。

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

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

将此 [`MapiTask`](../) 保存到给定的流。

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

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


