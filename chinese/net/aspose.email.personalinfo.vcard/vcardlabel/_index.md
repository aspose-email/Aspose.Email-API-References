---
title: "类 VCardLabel"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardLabel 类。表示 vCard LABEL 标签属性，将送货地址作为已格式化的文本，准备打印在邮件标签上"
type: docs
weight: 18680
url: /zh/net/aspose.email.personalinfo.vcard/vcardlabel/
---
## VCardLabel class

表示 vCard (LABEL) 的标签属性：格式化为文本的送达地址，可直接打印在邮寄标签上。

```csharp
public sealed class VCardLabel
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email.personalinfo.vcard/vcardlabel/address/) { get; set; } | 获取或设置送货地址的格式化文本。 |
| [AddressType](../../aspose.email.personalinfo.vcard/vcardlabel/addresstype/) { get; set; } | 获取或设置地址的类型。 |

## 备注

联系人的标签存放在 [`Labels`](../vcardcontact/labels/) 中。标签携带与 [`VCardDeliveryAddress`](../vcarddeliveryaddress/) 相同的地址，但以一个文本块的形式而不是拆分为各部分，因此 [`Address`](./address/) 中的换行是有意义的。

为标签指定与其所属送货地址相同的 [`AddressType`](./addresstype/)，以便读取器能够将两者配对。

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


