---
title: "类 VCardIdentificationInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardIdentificationInfo 类。表示 vCard 的标识属性，包括联系人的姓名、昵称、照片以及与其相关的个人日期。"
type: docs
weight: 18670
url: /zh/net/aspose.email.personalinfo.vcard/vcardidentificationinfo/
---
## VCardIdentificationInfo class

表示 vCard 的标识属性：联系人的姓名、昵称、照片以及与其个人相关的日期。

```csharp
public sealed class VCardIdentificationInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardIdentificationInfo](vcardidentificationinfo/)() | 初始化一个没有姓名和照片的 `VCardIdentificationInfo` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Anniversary](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/anniversary/) { get; set; } | 获取或设置联系人的纪念日。 |
| [Birthday](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/birthday/) { get; set; } | 获取或设置联系人的生日。 |
| [DisplayName](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/displayname/) { get; set; } | 获取或设置联系人的显示名称。 |
| [FullName](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/fullname/) { get; set; } | 获取或设置联系人的结构化姓名。 |
| [Gender](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/gender/) { get; set; } | 获取或设置联系人的性别。 |
| [Nickname](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/nickname/) { get; set; } | 获取或设置联系人的昵称。 |
| [Photo](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/photo/) { get; set; } | 获取或设置联系人的照片。 |

## 备注

此组通过[`IdentificationInfo`](../vcardcontact/identificationinfo/)访问。它收集 vCard 属性 N、FN、NICKNAME、BDAY、ANNIVERSARY、PHOTO 和 GENDER。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.IdentificationInfo.DisplayName);
Console.WriteLine(contact.IdentificationInfo.FullName.FamilyName);
Console.WriteLine(contact.IdentificationInfo.Birthday.ToShortDateString());
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


