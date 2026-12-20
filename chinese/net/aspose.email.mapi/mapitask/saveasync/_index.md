---
title: "MapiTask.SaveAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiTask 方法。异步地使用指定格式将此 MapiTask 保存到给定的流。支持的保存格式为 MSG。"
type: docs
weight: 260
url: /zh/net/aspose.email.mapi/mapitask/saveasync/
---
## SaveAsync(Stream, TaskSaveFormat, CancellationToken) {#saveasync}

异步地使用指定格式将此 [`MapiTask`](../) 保存到给定的流。支持的保存格式为 MSG。

```csharp
public Task SaveAsync(Stream stream, TaskSaveFormat saveFormat, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要保存到的流。 |
| saveFormat | TaskSaveFormat | 保存格式。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |
| NotSupportedException | 不支持指定的格式。 |

### 另请参见

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, TaskSaveFormat, CancellationToken) {#saveasync_2}

异步地使用指定格式将此 [`MapiTask`](../) 保存到文件。支持的保存格式是 MSG。

```csharp
public Task SaveAsync(string filePath, TaskSaveFormat saveFormat, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 文件名。 |
| saveFormat | TaskSaveFormat | 保存格式。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| NotSupportedException | 某些保存选项不受支持 |

### 另请参见

* enum [TaskSaveFormat](../../tasksaveformat/)
* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_1}

异步地将此 [`MapiTask`](../) 保存到给定的流。支持的保存格式是 MSG。

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要保存到的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, CancellationToken) {#saveasync_3}

异步地将此 [`MapiTask`](../) 保存到文件。支持的保存格式是 MSG。

```csharp
public Task SaveAsync(string filePath, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 文件名。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |

### 另请参见

* class [MapiTask](../)
* namespace [Aspose.Email.Mapi](../../mapitask/)
* assembly [Aspose.Email](../../../)


