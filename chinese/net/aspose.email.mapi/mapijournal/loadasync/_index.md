---
title: "MapiJournal.LoadAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiJournal 方法。异步从指定文件加载 MapiJournal"
type: docs
weight: 130
url: /zh/net/aspose.email.mapi/mapijournal/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

异步从指定文件加载一个 [`MapiJournal`](../)。

```csharp
public static Task<MapiJournal> LoadAsync(string filePath, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要加载的文件路径。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回从指定文件加载的 [`MapiJournal`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的文件不存在。 |
| InvalidOperationException | 文件不包含日志项。 |

### 另请参见

* class [MapiJournal](../)
* namespace [Aspose.Email.Mapi](../../mapijournal/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

异步从指定流加载一个 [`MapiJournal`](../)。

```csharp
public static Task<MapiJournal> LoadAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要加载的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个从指定流加载的 [`MapiJournal`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| InvalidOperationException | 流不包含日志项。 |

### 另请参见

* class [MapiJournal](../)
* namespace [Aspose.Email.Mapi](../../mapijournal/)
* assembly [Aspose.Email](../../../)


