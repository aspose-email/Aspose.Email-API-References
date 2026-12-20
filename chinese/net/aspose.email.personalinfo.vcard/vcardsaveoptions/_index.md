---
title: "类 VCardSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardSaveOptions 类。表示将联系人保存为 vCard VCF 文件的选项。"
type: docs
weight: 18740
url: /zh/net/aspose.email.personalinfo.vcard/vcardsaveoptions/
---
## VCardSaveOptions class

表示将联系人保存到 vCard (VCF) 文件的选项。

```csharp
public sealed class VCardSaveOptions : ContactSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardSaveOptions](vcardsaveoptions/#constructor)() | 使用默认设置初始化 `VCardSaveOptions` 类的新实例。 |
| [VCardSaveOptions](vcardsaveoptions/#constructor_1)(VCardVersion) | 为指定版本初始化 `VCardSaveOptions` 类的新实例，并启用扩展属性。 |
| [VCardSaveOptions](vcardsaveoptions/#constructor_2)(VCardVersion, bool) | 为指定版本初始化 `VCardSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Default](../../aspose.email.personalinfo.vcard/vcardsaveoptions/default/) { get; } | 获取默认保存选项的新实例：vCard 版本 2.1，已启用扩展属性。 |
| [PreferredTextEncoding](../../aspose.email.personalinfo.vcard/vcardsaveoptions/preferredtextencoding/) { get; set; } | 获取或设置联系人写入时使用的编码。 |
| [ProductId](../../aspose.email.mapi/contactsaveoptions/productid/) { get; set; } | 获取或设置创建 vCard 的产品标识符，写入其 `PRODID` 属性。 |
| [SaveFormat](../../aspose.email.mapi/contactsaveoptions/saveformat/) { get; } | 获取此选项对象保存到的格式。 |
| [UseExtensions](../../aspose.email.personalinfo.vcard/vcardsaveoptions/useextensions/) { get; set; } | 获取或设置指示是否可以使用扩展属性的值。 |
| [Version](../../aspose.email.mapi/contactsaveoptions/version/) { get; set; } | 获取或设置要写入的 vCard 版本。仅在将联系人保存为 vCard 时使用。 |

## 备注

这些选项决定写入的格式版本以及是否包含非标准的扩展属性。将实例传递给 [`Save`](../../aspose.email.personalinfo/contact/save/) 或传递给 [`VCardContact`](../vcardcontact/) 的 `Save` 方法之一。

使用 [`Default`](./default/) 获取常用设置：版本 2.1，已启用扩展属性。

## 示例

[C#]

```csharp
// 保存为 vCard 3.0（不含扩展属性）。
var saveOptions = new VCardSaveOptions(VCardVersion.V30, false);
contact.Save("john-doe.vcf", saveOptions);
```

### 另请参见

* class [ContactSaveOptions](../../aspose.email.mapi/contactsaveoptions/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


