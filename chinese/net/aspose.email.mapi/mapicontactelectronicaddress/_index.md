---
title: "类 MapiContactElectronicAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiContactElectronicAddress 类。联系人的电子邮件地址或传真号码"
type: docs
weight: 17140
url: /zh/net/aspose.email.mapi/mapicontactelectronicaddress/
---
## MapiContactElectronicAddress class

联系人的电子邮件地址或传真号码。

```csharp
public sealed class MapiContactElectronicAddress : MapiContactAddress
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor)() | 初始化 `MapiContactElectronicAddress` 类的新实例。 |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor_1)(string) | 使用电子邮件地址初始化 `MapiContactElectronicAddress` 类的新实例。 |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor_2)(string, string) | 使用传真号码和电子邮件地址初始化 `MapiContactElectronicAddress` 类的新实例。 |
| [MapiContactElectronicAddress](mapicontactelectronicaddress/#constructor_3)(string, string, string) | 初始化 `MapiContactElectronicAddress` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AddressType](../../aspose.email.mapi/mapicontactelectronicaddress/addresstype/) { get; set; } | 获取或设置地址的类型，例如 `SMTP` 或 `EX`（Exchange）。 |
| [DisplayName](../../aspose.email.mapi/mapicontactelectronicaddress/displayname/) { get; set; } | 获取或设置显示的地址名称。 |
| [EmailAddress](../../aspose.email.mapi/mapicontactelectronicaddress/emailaddress/) { get; set; } | 获取或设置电子邮件地址。 |
| [FaxNumber](../../aspose.email.mapi/mapicontactelectronicaddress/faxnumber/) { get; set; } | 获取或设置传真号码。 |
| [IsEmpty](../../aspose.email.mapi/mapicontactelectronicaddress/isempty/) { get; } | 获取一个值，指示地址的所有字段是否未设置。 |
| [OriginalDisplayName](../../aspose.email.mapi/mapicontactelectronicaddress/originaldisplayname/) { get; set; } | 获取或设置地址的 SMTP 形式，当地址本身为其他类型时使用。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Equals](../../aspose.email.mapi/mapicontactelectronicaddress/equals/)(object) | 确定指定的对象是否等于当前对象。 |
| override [GetHashCode](../../aspose.email.mapi/mapicontactelectronicaddress/gethashcode/)() | 返回该地址的哈希码。 |
| override [ToString](../../aspose.email.mapi/mapicontactelectronicaddress/tostring/)() | 返回表示当前对象的字符串。 |
| [implicit operator](../../aspose.email.mapi/mapicontactelectronicaddress/op_implicit/) | 执行从 String 到 `MapiContactElectronicAddress` 的隐式转换。 |

## 备注

字符串会隐式转换为此类，因此可以直接分配电子邮件地址：`contact.ElectronicAddresses.Email1 = "alice@example.com";`。

### 另请参见

* class [MapiContactAddress](../mapicontactaddress/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


