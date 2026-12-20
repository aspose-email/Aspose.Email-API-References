---
title: "类 VCardEmail"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardEmail 类。表示 vCard EMAIL 的电子邮件属性。"
type: docs
weight: 18600
url: /zh/net/aspose.email.personalinfo.vcard/vcardemail/
---
## VCardEmail class

表示 vCard (EMAIL) 的电子邮件属性。

```csharp
public sealed class VCardEmail : VCardHeaderInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardEmail](vcardemail/)() | 使用无地址且无类型初始化 `VCardEmail` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EmailAddress](../../aspose.email.personalinfo.vcard/vcardemail/emailaddress/) { get; set; } | 获取或设置电子邮件地址。 |
| [EmailType](../../aspose.email.personalinfo.vcard/vcardemail/emailtype/) { get; set; } | 获取或设置电子邮件地址的类型。 |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | 获取属性的参数。 |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | 获取或设置属性的值是存储在 vCard 中还是引用自 vCard。 |

## 备注

联系人的电子邮件地址存放在 [`Emails`](../vcardcontact/emails/)。设置 [`EmailType`](./emailtype/) 以指明地址的类型；该值可以组合多种类型。

## 示例

[C#]

```csharp
var email = new VCardEmail();
email.EmailAddress = "john.doe@company.com";
email.EmailType = VCardEmailType.INTERNET | VCardEmailType.PREF;
```

### 另请参见

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


