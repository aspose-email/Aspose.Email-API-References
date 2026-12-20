---
title: "MapiMessage.SaveAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。异步将此 MapiMessage 保存到指定文件。"
type: docs
weight: 420
url: /zh/net/aspose.email.mapi/mapimessage/saveasync/
---
## SaveAsync(string, CancellationToken) {#saveasync_3}

异步将此 [`MapiMessage`](../) 保存到指定文件。

```csharp
public Task SaveAsync(string fileName, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 用于保存消息的文件名。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *fileName* 为 `null` 或 `empty`。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, SaveOptions, CancellationToken) {#saveasync_2}

异步将此 [`MapiMessage`](../) 保存到指定文件并使用指定选项。

```csharp
public Task SaveAsync(string fileName, SaveOptions options, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 用于保存消息的文件名。 |
| options | SaveOptions | 保存消息的选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *fileName* 为 `null` 或 `empty`。 |
| ArgumentNullException | *options* is `null`. |

### 另请参见

* class [SaveOptions](../../../aspose.email/saveoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_1}

异步将此 [`MapiMessage`](../) 保存到指定流。

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于保存消息的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, SaveOptions, CancellationToken) {#saveasync}

异步将此 [`MapiMessage`](../) 保存到指定流并使用指定选项。

```csharp
public Task SaveAsync(Stream stream, SaveOptions options, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于保存消息的流。 |
| options | SaveOptions | 保存消息的选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |
| ArgumentNullException | *options* is `null`. |

### 另请参见

* class [SaveOptions](../../../aspose.email/saveoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


