---
title: "类 VCardDeliveryAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddress 类。表示 vCard ADR 的送达地址属性，已拆分为各部分"
type: docs
weight: 18570
url: /zh/net/aspose.email.personalinfo.vcard/vcarddeliveryaddress/
---
## VCardDeliveryAddress class

表示 vCard (ADR) 的送达地址属性，已拆分为各部分。

```csharp
public sealed class VCardDeliveryAddress
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardDeliveryAddress](vcarddeliveryaddress/)() | 初始化 `VCardDeliveryAddress` 类的新实例，所有部分均未设置。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AddressType](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/addresstype/) { get; set; } | 获取或设置地址的类型。 |
| [CountryName](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/countryname/) { get; set; } | 获取或设置地址的国家。 |
| [ExtendedAddress](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/extendedaddress/) { get; set; } | 获取或设置地址的扩展部分。 |
| [Locality](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/locality/) { get; set; } | 获取或设置地址的城市或镇。 |
| [PoBox](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/pobox/) { get; set; } | 获取或设置地址的邮政信箱。 |
| [PostalCode](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/postalcode/) { get; set; } | 获取或设置地址的邮政编码。 |
| [Region](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/region/) { get; set; } | 获取或设置地址的州、省或地区。 |
| [Street](../../aspose.email.personalinfo.vcard/vcarddeliveryaddress/street/) { get; set; } | 获取或设置地址的街道。 |

## 备注

联系人的地址存储在[`DeliveryAddresses`](../vcardcontact/deliveryaddresses/)中。设置[`AddressType`](./addresstype/)以指明地址的类型；该值可以组合多种类型。

若需要将相同地址作为单块文本打印在标签上，请参阅[`VCardLabel`](../vcardlabel/)。

## 示例

[C#]

```csharp
var address = new VCardDeliveryAddress();
address.Street = "123 Main Street";
address.Locality = "New York";
address.Region = "NY";
address.PostalCode = "10001";
address.CountryName = "United States of America";
address.AddressType = VCardDeliveryAddressType.WORK | VCardDeliveryAddressType.POSTAL;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


