---
title: "MapiMessage.LoadAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。异步从指定文件加载 MapiMessage"
type: docs
weight: 480
url: /zh/net/aspose.email.mapi/mapimessage/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_3}

异步从指定文件加载一个 [`MapiMessage`](../)。

```csharp
public static Task<MapiMessage> LoadAsync(string fileName, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 用于加载消息的文件名。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个从指定文件加载的 [`MapiMessage`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *fileName* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的文件不存在。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync_1}

异步从指定流加载一个 [`MapiMessage`](../)。

```csharp
public static Task<MapiMessage> LoadAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于加载消息的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个从指定流加载的 [`MapiMessage`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, LoadOptions, CancellationToken) {#loadasync_2}

异步从指定文件使用指定选项加载一个 [`MapiMessage`](../)。

```csharp
public static Task<MapiMessage> LoadAsync(string fileName, LoadOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 用于加载消息的文件名。 |
| options | LoadOptions | 加载消息的选项。如果 `null`，则从数据检测格式：MSG 使用 [`MsgLoadOptions`](../../../aspose.email/msgloadoptions/) 加载，其他则使用 [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) 加载。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个从指定文件加载的 [`MapiMessage`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *fileName* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的文件不存在。 |

### 另请参见

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, LoadOptions, CancellationToken) {#loadasync}

异步从指定流使用指定选项加载一个 [`MapiMessage`](../)。

```csharp
public static Task<MapiMessage> LoadAsync(Stream stream, LoadOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于加载消息的流。 |
| options | LoadOptions | 加载消息的选项。如果 `null`，则从数据检测格式：MSG 使用 [`MsgLoadOptions`](../../../aspose.email/msgloadoptions/) 加载，其他则使用 [`EmlLoadOptions`](../../../aspose.email/emlloadoptions/) 加载。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个从指定流加载的 [`MapiMessage`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


