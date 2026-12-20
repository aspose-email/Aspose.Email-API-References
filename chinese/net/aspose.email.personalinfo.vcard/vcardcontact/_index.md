---
title: "类 VCardContact"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardContact 类。表示从 vCard VCF 文件读取或写入的联系人，其属性保存在 vCard 格式定义的组中。"
type: docs
weight: 18560
url: /zh/net/aspose.email.personalinfo.vcard/vcardcontact/
---
## VCardContact class

表示从 vCard (VCF) 文件读取或写入的联系人，其属性保存在 vCard 格式定义的组中。

```csharp
public sealed class VCardContact
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardContact](vcardcontact/)() | 初始化 `VCardContact` 类的一个新的空实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [DeliveryAddresses](../../aspose.email.personalinfo.vcard/vcardcontact/deliveryaddresses/) { get; set; } | 获取或设置联系人的送达地址。 |
| [Emails](../../aspose.email.personalinfo.vcard/vcardcontact/emails/) { get; set; } | 获取或设置联系人的电子邮件地址。 |
| [ExplanatoryInfo](../../aspose.email.personalinfo.vcard/vcardcontact/explanatoryinfo/) { get; set; } | 获取或设置联系人的说明属性。 |
| [ExtendedProperties](../../aspose.email.personalinfo.vcard/vcardcontact/extendedproperties/) { get; set; } | 获取 vCard 格式未定义的属性。 |
| [Geo](../../aspose.email.personalinfo.vcard/vcardcontact/geo/) { get; set; } | 获取或设置联系人的地理位置。 |
| [IdentificationInfo](../../aspose.email.personalinfo.vcard/vcardcontact/identificationinfo/) { get; set; } | 获取或设置联系人的身份属性。 |
| [Labels](../../aspose.email.personalinfo.vcard/vcardcontact/labels/) { get; set; } | 获取或设置联系人的送达地址（格式化文本）。 |
| [Mailer](../../aspose.email.personalinfo.vcard/vcardcontact/mailer/) { get; set; } | 获取或设置联系人使用的电子邮件程序。 |
| [Organization](../../aspose.email.personalinfo.vcard/vcardcontact/organization/) { get; set; } | 获取或设置联系人的组织属性。 |
| [Security](../../aspose.email.personalinfo.vcard/vcardcontact/security/) { get; set; } | 获取或设置联系人的安全属性。 |
| [TelephoneNumbers](../../aspose.email.personalinfo.vcard/vcardcontact/telephonenumbers/) { get; set; } | 获取或设置联系人的电话号码。 |
| [TimeZone](../../aspose.email.personalinfo.vcard/vcardcontact/timezone/) { get; set; } | 获取或设置联系人所在的时区。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load)(Stream) | 从包含 vCard 的指定流读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_2)(string) | 从指定的 vCard 文件读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_1)(Stream, VCardLoadOptions) | 从包含 vCard 的指定流读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_3)(string, VCardLoadOptions) | 从指定的 vCard 文件读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save)(Stream) | 将此 `VCardContact` 保存到给定的流中，使用 vCard 格式。支持的 vCard 版本为 2.1。 |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_3)(string) | 使用默认选项将此 `VCardContact` 保存到 vCard 文件。支持的 vCard 版本为 2.1。 |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_1)(Stream, ContactSaveFormat) | 使用默认选项将此 `VCardContact` 按指定格式保存到给定的流中。支持的保存格式为 vCard。 |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_2)(Stream, ContactSaveOptions) | 使用指定的保存选项将此 `VCardContact` 保存到给定的流中。支持的保存选项为 [`VCardSaveOptions`](../vcardsaveoptions/)。 |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_4)(string, ContactSaveFormat) | 使用默认选项将此 `VCardContact` 按给定格式保存到指定的文件中。支持的保存格式为 vCard。 |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_5)(string, ContactSaveOptions) | 使用指定的保存选项将此 `VCardContact` 保存到文件中。支持的保存选项为 [`VCardSaveOptions`](../vcardsaveoptions/)。 |
| static [IsMultiContacts](../../aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/#ismulticontacts)(Stream) | 检查指定的流是否包含多个联系人。 |
| static [IsMultiContacts](../../aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/#ismulticontacts_1)(string) | 检查指定的文件是否包含多个联系人。 |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple)(Stream) | 读取包含多个联系人的流中的每个联系人。 |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_2)(string) | 读取包含多个联系人的 vCard 文件中的每个联系人。 |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_1)(Stream, VCardLoadOptions) | 使用指定的选项读取包含多个联系人的流中的每个联系人。 |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_3)(string, VCardLoadOptions) | 使用指定的选项读取包含多个联系人的 vCard 文件中的每个联系人。 |
| static [LoadAsMultipleAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/#loadasmultipleasync)(Stream, VCardLoadOptions, CancellationToken) | 读取包含多个联系人的流中的每个联系人。 |
| static [LoadAsMultipleAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/#loadasmultipleasync_1)(string, VCardLoadOptions, CancellationToken) | 读取包含多个联系人的 vCard 文件中的每个联系人。 |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_1)(Stream, CancellationToken) | 从包含 vCard 的指定流读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_3)(string, CancellationToken) | 从指定的 vCard 文件读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync)(Stream, VCardLoadOptions, CancellationToken) | 从包含 vCard 的指定流读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_2)(string, VCardLoadOptions, CancellationToken) | 从指定的 vCard 文件读取 `VCardContact`。支持的 vCard 版本为 2.1 和 3.0。 |

## 备注

不同于提供单一平面属性集合的 [`Contact`](../../aspose.email.personalinfo/contact/)，此类镜像文件的结构：姓名和照片位于 [`IdentificationInfo`](./identificationinfo/)，雇主信息位于 [`Organization`](./organization/)，备注和网站位于 [`ExplanatoryInfo`](./explanatoryinfo/)，公钥位于 [`Security`](./security/)。当 vCard 属性本身很重要时使用它；日常处理联系详情时使用 [`Contact`](../../aspose.email.personalinfo/contact/)。

使用 [`Load`](./load/) 读取文件，或使用 [`LoadAsMultiple`](./loadasmultiple/) 读取包含多个联系人的文件——[`IsMultiContacts`](./ismulticontacts/) 指示使用哪一种。使用 [`Save`](./save/) 将联系人写回，并传入 [`VCardSaveOptions`](../vcardsaveoptions/) 以选择版本。

## 示例

此示例读取 vCard，修改一个细节并将其保存为 vCard 3.0。

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.IdentificationInfo.DisplayName);
contact.Organization.Title = "Senior Software Developer";

contact.Save("john-doe-v3.vcf", new VCardSaveOptions(VCardVersion.V30));
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


