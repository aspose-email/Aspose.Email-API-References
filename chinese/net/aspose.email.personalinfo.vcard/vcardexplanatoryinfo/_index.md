---
title: "类 VCardExplanatoryInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardExplanatoryInfo 类。表示 vCard 的说明属性，包括描述联系人的备注和类别、其所属的网站和声音以及 vCard 本身的账务细节。"
type: docs
weight: 18630
url: /zh/net/aspose.email.personalinfo.vcard/vcardexplanatoryinfo/
---
## VCardExplanatoryInfo class

表示 vCard 的说明属性：描述联系人的备注和类别，属于它的网站和声音，以及 vCard 本身的账务细节。

```csharp
public sealed class VCardExplanatoryInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardExplanatoryInfo](vcardexplanatoryinfo/)() | 使用空的类别和 URL 集合初始化 `VCardExplanatoryInfo` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Categories](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/categories/) { get; set; } | 获取联系人所属的类别。 |
| [FbUrl](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/fburl/) { get; set; } | 获取或设置可读取联系人空闲/忙碌信息的地址。 |
| [Note](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/note/) { get; set; } | 获取或设置关于联系人的自由文本备注。 |
| [ProdId](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/prodid/) { get; set; } | 获取或设置创建 vCard 的产品标识符。 |
| [Revision](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/revision/) { get; set; } | 获取或设置 VCard 最近一次修订的时间。 |
| [SortString](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/sortstring/) { get; set; } | 获取或设置用于对联系人排序的字符串。 |
| [Sound](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/sound/) { get; set; } | 获取或设置 VCard 的声音，通常包含联系人的姓名发音。 |
| [Uid](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/uid/) { get; set; } | 获取或设置联系人的全局唯一标识符。 |
| [Urls](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/urls/) { get; set; } | 获取联系人的网站地址。 |
| [Version](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/version/) { get; } | 获取读取联系人的 vCard 格式的版本。 |

## 备注

此组通过[`ExplanatoryInfo`](../vcardcontact/explanatoryinfo/)访问。它收集 vCard 属性 CATEGORIES、NOTE、PRODID、REV、SORT-STRING、SOUND、UID、FBURL、URL 和 VERSION。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.ExplanatoryInfo.Version);
Console.WriteLine(contact.ExplanatoryInfo.Note);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


