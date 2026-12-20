---
title: "MapiDistributionList.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiDistributionList 方法。将分发列表保存为 MSG 格式的文件"
type: docs
weight: 70
url: /zh/net/aspose.email.mapi/mapidistributionlist/save/
---
## Save(string) {#save_2}

以 MSG 格式将分发列表保存到文件中。

```csharp
public void Save(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要写入的文件路径。 |

### 另请参见

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## Save(string, MapiDistributionListSaveOptions) {#save_3}

使用指定的选项将分发列表保存到文件中。

```csharp
public void Save(string fileName, MapiDistributionListSaveOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要写入的文件路径。 |
| options | MapiDistributionListSaveOptions | 选项；[`SaveFormat`](../../contactsaveoptions/saveformat/) 选择 MSG 或 vCard。在 vCard 格式中，每个成员都写为单独的 vCard。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 格式为 vCard，且列表没有成员。 |
| NotSupportedException | 格式为 WebDAV，分发列表无法保存到该格式。 |

### 另请参见

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

以 MSG 格式将分发列表保存到流中。

```csharp
public void Save(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |

### 另请参见

* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, MapiDistributionListSaveOptions) {#save_1}

使用指定的选项将分发列表保存到流中。

```csharp
public void Save(Stream stream, MapiDistributionListSaveOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| options | MapiDistributionListSaveOptions | 选项；[`SaveFormat`](../../contactsaveoptions/saveformat/) 选择 MSG 或 vCard。在 vCard 格式中，每个成员都写为单独的 vCard。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 格式为 vCard，且列表没有成员。 |
| NotSupportedException | 格式为 WebDAV，分发列表无法保存到该格式。 |

### 另请参见

* class [MapiDistributionListSaveOptions](../../mapidistributionlistsaveoptions/)
* class [MapiDistributionList](../)
* namespace [Aspose.Email.Mapi](../../mapidistributionlist/)
* assembly [Aspose.Email](../../../)


