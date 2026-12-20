---
title: "MapiContact.LoadAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。异步从指定文件加载 MapiContact。"
type: docs
weight: 200
url: /zh/net/aspose.email.mapi/mapicontact/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

异步从指定文件加载 [`MapiContact`](../)。

```csharp
public static Task<MapiContact> LoadAsync(string filePath, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要加载的文件路径。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个已从指定文件加载的 [`MapiContact`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的文件不存在。 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

异步从指定流加载 [`MapiContact`](../)。

```csharp
public static Task<MapiContact> LoadAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要加载的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个已从指定流加载的 [`MapiContact`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| InvalidOperationException | 该流不包含联系人项。 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


