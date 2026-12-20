---
title: "类 VCardDeliveryAddressCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddressCollection 类。表示 VCardDeliveryAddress 对象的集合"
type: docs
weight: 18580
url: /zh/net/aspose.email.personalinfo.vcard/vcarddeliveryaddresscollection/
---
## VCardDeliveryAddressCollection class

表示一个由[`VCardDeliveryAddress`](../vcarddeliveryaddress/)对象组成的集合。

```csharp
public sealed class VCardDeliveryAddressCollection : List<VCardDeliveryAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardDeliveryAddressCollection](vcarddeliveryaddresscollection/)() | 默认构造函数。 |

## 备注

该集合保存单个[`VCardContact`](../vcardcontact/)的送达地址。

它派生自 List，因此所有列表操作，如 `Add`、`Remove`、`Count` 和索引，均可使用。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardDeliveryAddress address in contact.DeliveryAddresses)
{
    Console.WriteLine(address.Street);
}
```

### 另请参见

* class [VCardDeliveryAddress](../vcarddeliveryaddress/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


