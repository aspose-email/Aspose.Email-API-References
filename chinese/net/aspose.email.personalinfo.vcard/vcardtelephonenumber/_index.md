---
title: "类 VCardTelephoneNumber"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardTelephoneNumber 类。表示 vCard TEL 的电话号码属性"
type: docs
weight: 18780
url: /zh/net/aspose.email.personalinfo.vcard/vcardtelephonenumber/
---
## VCardTelephoneNumber class

表示 vCard (TEL) 的电话号码属性。

```csharp
public sealed class VCardTelephoneNumber : VCardHeaderInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardTelephoneNumber](vcardtelephonenumber/)() | 使用无号码和无类型初始化 `VCardTelephoneNumber` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | 获取属性的参数。 |
| [TelephoneNumber](../../aspose.email.personalinfo.vcard/vcardtelephonenumber/telephonenumber/) { get; set; } | 获取或设置电话号码。 |
| [TelephoneType](../../aspose.email.personalinfo.vcard/vcardtelephonenumber/telephonetype/) { get; set; } | 获取或设置电话号码的类型。 |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | 获取或设置属性的值是存储在 vCard 中还是引用自 vCard。 |

## 备注

联系人的电话号码存储在[`TelephoneNumbers`](../vcardcontact/telephonenumbers/)中。设置[`TelephoneType`](./telephonetype/)以指明号码的类型；该值可以组合多种类型。

## 示例

[C#]

```csharp
var number = new VCardTelephoneNumber();
number.TelephoneNumber = "+1 555 0100";
number.TelephoneType = VCardTelephoneType.CELL | VCardTelephoneType.WORK;
```

### 另请参见

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


