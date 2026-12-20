---
title: "类 MapiContactElectronicAddressPropertySet"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiContactElectronicAddressPropertySet 类。联系人 的电子邮件地址 Email1、Email2、Email3 以及主要、商务、家庭传真号码"
type: docs
weight: 17150
url: /zh/net/aspose.email.mapi/mapicontactelectronicaddresspropertyset/
---
## MapiContactElectronicAddressPropertySet class

联系人的电子邮件地址（Email1、Email2、Email3）和传真号码（主要、商务、住宅）。

```csharp
public sealed class MapiContactElectronicAddressPropertySet : MapiContactPropertySet
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiContactElectronicAddressPropertySet](mapicontactelectronicaddresspropertyset/#constructor)() | 初始化 `MapiContactElectronicAddressPropertySet` 类的新实例。 |
| [MapiContactElectronicAddressPropertySet](mapicontactelectronicaddresspropertyset/#constructor_1)(MapiPropertyCollection) | 从联系人属性初始化 `MapiContactElectronicAddressPropertySet` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BusinessFax](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/businessfax/) { get; set; } | 获取或设置商务传真号码。 |
| [DefaultEmailAddress](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/defaultemailaddress/) { get; set; } | 获取或设置在联系人没有地址且 [`UseAutocomplete`](./useautocomplete/) 为 `true` 时使用的地址，作为 [`Email1`](./email1/)。 |
| [Email1](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/email1/) { get; set; } | 获取或设置第一个电子邮件地址。 |
| [Email2](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/email2/) { get; set; } | 获取或设置第二个电子邮件地址。 |
| [Email3](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/email3/) { get; set; } | 获取或设置第三个电子邮件地址。 |
| [HomeFax](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/homefax/) { get; set; } | 获取或设置家庭传真号码。 |
| [IsEmpty](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/isempty/) { get; } | 获取一个值，指示是否未设置地址。 |
| [PrimaryFax](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/primaryfax/) { get; set; } | 获取或设置主要传真号码。 |
| [UseAutocomplete](../../aspose.email.mapi/mapicontactelectronicaddresspropertyset/useautocomplete/) { get; set; } | 获取或设置一个值，指示在联系人没有地址时是否使用 [`DefaultEmailAddress`](./defaultemailaddress/)。默认值为 `true`。 |

### 另请参见

* class [MapiContactPropertySet](../mapicontactpropertyset/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


