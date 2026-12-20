---
title: "MapiDistributionList.LoadAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiDistributionList 方法。异步从指定文件加载 MapiDistributionList"
type: docs
weight: 100
url: /zh/net/aspose.email.mapi/mapidistributionlist/loadasync/
---
## LoadAsync(string, CancellationToken) {#loadasync_1}

异步从指定文件加载 [`MapiDistributionList`](../)。

```csharp
public static Task<MapiDistributionList> LoadAsync(string filePath, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要加载的文件路径。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个已从指定文件加载的 [`MapiDistributionList`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty`。 |
| FileNotFoundException | 指定的文件不存在。 |
| InvalidOperationException | 文件不包含分发列表项。 |

### 另请参见

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, CancellationToken) {#loadasync}

异步从指定流加载 [`MapiDistributionList`](../)。

```csharp
public static Task<MapiDistributionList> LoadAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要加载的流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回一个已从指定流加载的 [`MapiDistributionList`](../) 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| InvalidOperationException | 流不包含分发列表项。 |

### 另请参见

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


