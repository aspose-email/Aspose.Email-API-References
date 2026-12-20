---
title: "VCardContact.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "VCardContact 方法。从指定的 vCard 文件读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0。"
type: docs
weight: 20
url: /zh/net/aspose.email.personalinfo.vcard/vcardcontact/load/
---
## Load(string) {#load_2}

从指定的 vCard 文件读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static VCardContact Load(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的 vCard 文件路径。 |

### 返回值

从文件中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

## 备注

一个包含多个联系人的文件仅返回第一个；使用 [`LoadAsMultiple`](../loadasmultiple/) 可读取全部。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
```

### 另请参见

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(string, VCardLoadOptions) {#load_3}

从指定的 vCard 文件读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static VCardContact Load(string filePath, VCardLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的 vCard 文件路径。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |

### 返回值

从文件中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

从包含 VCard 的指定流读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static VCardContact Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

从流中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

## 备注

一个包含多个联系人的流仅返回第一个；使用 [`LoadAsMultiple`](../loadasmultiple/) 可读取全部。

### 另请参见

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, VCardLoadOptions) {#load_1}

从包含 VCard 的指定流读取一个 [`VCardContact`](../)。支持的 vCard 版本为 2.1 和 3.0。

```csharp
public static VCardContact Load(Stream stream, VCardLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |

### 返回值

从流中读取的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


