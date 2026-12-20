---
title: "MapiCalendar.LoadAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiCalendar 方法。 异步加载指定文件中的 MapiCalendar"
type: docs
weight: 300
url: /zh/net/aspose.email.mapi/mapicalendar/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

异步加载指定文件中的 [`MapiCalendar`](../)。

```csharp
public static Task<MapiCalendar> LoadAsync(string filePath, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要加载的文件路径。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个已从指定文件加载的 [`MapiCalendar`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的文件不存在。 |

### 另请参见

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

异步加载指定流中的 [`MapiCalendar`](../)。

```csharp
public static Task<MapiCalendar> LoadAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要加载的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个从指定流加载的 [`MapiCalendar`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| InvalidOperationException | 该流不包含日历项。 |

### 另请参见

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


