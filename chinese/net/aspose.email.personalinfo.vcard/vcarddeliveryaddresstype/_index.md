---
title: "枚举 VCardDeliveryAddressType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardDeliveryAddressType 枚举。枚举 vCard 可能拥有的送货地址类型。"
type: docs
weight: 18590
url: /zh/net/aspose.email.personalinfo.vcard/vcarddeliveryaddresstype/
---
## VCardDeliveryAddressType enumeration

枚举 vCard 可能包含的送货地址类型。

```csharp
[Flags]
public enum VCardDeliveryAddressType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未指定类型。 |
| POSTAL | `1` | 可以投递邮件的地址。 |
| PREF | `2` | 优先使用的地址。 |
| DOM | `4` | 联系国内的地址。 |
| PARCEL | `8` | 可以投递包裹的地址。 |
| HOME | `10` | 联系人的家庭地址。 |
| WORK | `20` | 联系人的工作地点地址。 |
| INTL | `40` | 联系人的国外地址。 |

## 备注

此枚举支持位运算组合，因为一个地址常常同时具备多种类型，例如既是家庭地址又是首选邮寄地址。

与 [`AddressType`](../vcarddeliveryaddress/addresstype/) 一起使用。它对应 vCard ADR 属性的 TYPE 参数。

## 示例

[C#]

```csharp
// 首选的家庭邮寄地址
var type = VCardDeliveryAddressType.HOME
    | VCardDeliveryAddressType.POSTAL
    | VCardDeliveryAddressType.PREF;
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


