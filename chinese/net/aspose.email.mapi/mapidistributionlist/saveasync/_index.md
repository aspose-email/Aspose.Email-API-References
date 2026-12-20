---
title: "MapiDistributionList.SaveAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiDistributionList 方法。异步保存指定的文件名。"
type: docs
weight: 80
url: /zh/net/aspose.email.mapi/mapidistributionlist/saveasync/
---
## SaveAsync(string, MapiDistributionListSaveOptions, CancellationToken) {#saveasync_2}

异步保存指定的文件名。

```csharp
public Task SaveAsync(string fileName, MapiDistributionListSaveOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的名称。 |
| options | MapiDistributionListSaveOptions | 用于保存 DistributionList 的附加选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 如果 DistributionList 为空，则抛出异常。 |
| NotSupportedException | 如果 DistributionList 在 WebDav 中保存，则抛出异常。 |

### 另请参见

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, MapiDistributionListSaveOptions, CancellationToken) {#saveasync}

异步保存指定的流。

```csharp
public Task SaveAsync(Stream stream, MapiDistributionListSaveOptions options, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 该流。 |
| options | MapiDistributionListSaveOptions | 用于保存 DistributionList 的附加选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 如果 DistributionList 为空，则抛出异常。 |
| NotSupportedException | 如果 DistributionList 在 WebDav 中保存，则抛出异常。 |

### 另请参见

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, CancellationToken) {#saveasync_3}

异步保存指定的文件名。

```csharp
public Task SaveAsync(string fileName, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的名称。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 另请参见

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_1}

异步保存指定的流。

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 该流。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 另请参见

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


