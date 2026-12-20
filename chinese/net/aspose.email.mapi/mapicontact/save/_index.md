---
title: "MapiContact.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。将联系人保存为 vCard 2.1 文件"
type: docs
weight: 160
url: /zh/net/aspose.email.mapi/mapicontact/save/
---
## Save(string) {#save_3}

将联系人保存到 vCard 2.1 文件中。

```csharp
public void Save(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

使用默认选项将联系人保存到指定格式的文件中。

```csharp
public void Save(string filePath, ContactSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |
| saveFormat | ContactSaveFormat | 格式：vCard（默认）、WebDAV 或 MSG。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| NotSupportedException | *saveFormat* 不受支持。 |

### 另请参见

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

使用指定的选项将联系人保存到文件中。

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |
| saveOptions | ContactSaveOptions | 这些选项；其类决定格式：[`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/)、[`WebDavContactSaveOptions`](../../webdavcontactsaveoptions/) 或 [`MapiContactSaveOptions`](../../mapicontactsaveoptions/)。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| ArgumentNullException | *saveOptions* 为 `null`。 |
| NotSupportedException | *saveOptions* 中的 vCard 版本不受支持。 |

### 另请参见

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

将联系人保存到 vCard 2.1 格式的流中。

```csharp
public void Save(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

使用默认选项将联系人保存到指定格式的流中。

```csharp
public void Save(Stream stream, ContactSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveFormat | ContactSaveFormat | 格式：vCard（默认）、WebDAV 或 MSG。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |
| NotSupportedException | *saveFormat* 不受支持。 |

### 另请参见

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

使用指定的选项将联系人保存到流中。

```csharp
public void Save(Stream stream, ContactSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveOptions | ContactSaveOptions | 这些选项；其类决定格式：[`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/)、[`WebDavContactSaveOptions`](../../webdavcontactsaveoptions/) 或 [`MapiContactSaveOptions`](../../mapicontactsaveoptions/)。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 或 *saveOptions* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |
| ArgumentException | *saveOptions* 的格式与其类不匹配。 |
| NotSupportedException | *saveOptions* 中的 vCard 版本不受支持。 |

### 另请参见

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


