---
title: "VCardContact.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "VCardContact 方法。使用默认选项将此 VCardContact 保存到 vCard 文件。支持的 vCard 版本为 2.1"
type: docs
weight: 150
url: /zh/net/aspose.email.personalinfo.vcard/vcardcontact/save/
---
## Save(string) {#save_3}

将此 [`VCardContact`](../) 保存到 vCard 文件，使用默认选项。支持的 vCard 版本为 2.1。

```csharp
public void Save(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

## 备注

使用 `Save` 与 [`VCardSaveOptions`](../../vcardsaveoptions/) 来写入该格式的另一个版本。

### 另请参见

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

将此 [`VCardContact`](../) 保存到指定文件的给定格式，使用默认选项。支持的保存格式为 vCard。

```csharp
public void Save(string filePath, ContactSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |
| saveFormat | ContactSaveFormat | 保存联系人的格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| NotSupportedException | *saveFormat* 不是受支持的格式。 |

### 另请参见

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

使用指定的保存选项将此 [`VCardContact`](../) 保存到文件。支持的保存选项为 [`VCardSaveOptions`](../../vcardsaveoptions/)。

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |
| saveOptions | ContactSaveOptions | 控制联系人写入方式的选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| ArgumentNullException | *saveOptions* 为 `null`。 |
| NotSupportedException | 不支持指定的保存选项。 |

## 示例

[C#]

```csharp
contact.Save("john-doe.vcf", new VCardSaveOptions(VCardVersion.V40));
```

### 另请参见

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

将此 [`VCardContact`](../) 保存到给定的流中，使用 vCard 格式。支持的 vCard 版本为 2.1。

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

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

使用默认选项，将此 [`VCardContact`](../) 保存到给定的流中，采用指定的格式。支持的保存格式为 vCard。

```csharp
public void Save(Stream stream, ContactSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveFormat | ContactSaveFormat | 保存联系人的格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入，或 *saveFormat* 不是受支持的格式。 |

### 另请参见

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

使用指定的保存选项，将此 [`VCardContact`](../) 保存到给定的流中。支持的保存选项为 [`VCardSaveOptions`](../../vcardsaveoptions/)。

```csharp
public void Save(Stream stream, ContactSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveOptions | ContactSaveOptions | 控制联系人写入方式的选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 或 *saveOptions* 为 `null`。 |
| ArgumentException | *saveOptions* 无效。 |
| NotSupportedException | *stream* 不支持写入，或指定的保存选项不受支持。 |

### 另请参见

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


