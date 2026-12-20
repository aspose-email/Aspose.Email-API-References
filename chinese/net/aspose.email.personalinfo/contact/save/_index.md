---
title: "Contact.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Contact 方法。将此 Contact 保存到给定的流中，使用 vCard 格式。支持的 vCard 版本为 2.1"
type: docs
weight: 400
url: /zh/net/aspose.email.personalinfo/contact/save/
---
## Save(Stream) {#save}

将此 [`Contact`](../) 保存到给定的流中，使用 vCard 格式。支持的 vCard 版本为 2.1。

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

* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_3}

将此 [`Contact`](../) 保存到使用默认选项的 vCard 文件中。支持的 vCard 版本为 2.1。

```csharp
public void Save(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的 vCard 文件路径。若文件已存在，将被覆盖。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

## 示例

[C#]

```csharp
contact.Save("john-doe.vcf");
```

### 另请参见

* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

使用指定的保存选项将此 [`Contact`](../) 保存到文件。支持的保存选项为 [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/)。

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的 vCard 文件路径。若文件已存在，将被覆盖。 |
| saveOptions | ContactSaveOptions | 控制联系人写入方式的选项。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| ArgumentNullException | *saveOptions* 为 `null`。 |
| NotSupportedException | 不支持指定的保存选项。 |

### 另请参见

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

使用默认选项将此 [`Contact`](../) 保存到指定文件的给定格式。支持的保存格式为 vCard。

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
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

使用默认选项将此 [`Contact`](../) 保存到给定流的指定格式中。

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
| NotSupportedException | *saveFormat* 不是受支持的格式。 |

### 另请参见

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

使用指定的保存选项将此 [`Contact`](../) 保存到给定的流中。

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
| NotSupportedException | 不支持指定的保存选项。 |

### 另请参见

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)


