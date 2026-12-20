---
title: "MapiDistributionList.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiDistributionList 方法。从指定文件加载 MapiDistributionList"
type: docs
weight: 30
url: /zh/net/aspose.email.mapi/mapidistributionlist/load/
---
## Load(string) {#load_1}

从指定文件加载一个 [`MapiDistributionList`](../)。

```csharp
public static MapiDistributionList Load(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要加载的文件路径。 |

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

## Load(Stream) {#load}

从指定流加载一个 [`MapiDistributionList`](../)。

```csharp
public static MapiDistributionList Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要加载的流。 |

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


