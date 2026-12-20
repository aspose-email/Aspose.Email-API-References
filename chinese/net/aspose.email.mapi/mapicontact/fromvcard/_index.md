---
title: "MapiContact.FromVCard"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。从 vCard 文件加载联系人。支持 vCard 2.1 和 3.0 版本"
type: docs
weight: 20
url: /zh/net/aspose.email.mapi/mapicontact/fromvcard/
---
## FromVCard(string) {#fromvcard_3}

从 vCard 文件加载联系人。支持 vCard 2.1 和 3.0 版本。

```csharp
public static MapiContact FromVCard(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | vCard 文件的路径。 |

### 返回值

已加载的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(string, VCardLoadOptions) {#fromvcard_4}

从 vCard 文件加载联系人。支持 vCard 2.1 和 3.0 版本。

```csharp
public static MapiContact FromVCard(string filePath, VCardLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | vCard 文件的路径。 |
| options | VCardLoadOptions | 加载 vCard 的选项。 |

### 返回值

已加载的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(Stream) {#fromvcard}

从包含 vCard 的流中加载联系人。支持 vCard 2.1 和 3.0 版本。

```csharp
public static MapiContact FromVCard(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

已加载的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(Stream, VCardLoadOptions) {#fromvcard_1}

从包含 vCard 的流中加载联系人。支持 vCard 2.1 和 3.0 版本。

```csharp
public static MapiContact FromVCard(Stream stream, VCardLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | VCardLoadOptions | 加载 vCard 的选项。 |

### 返回值

已加载的联系人。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


