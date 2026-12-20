---
title: "类 VCardTelephoneNumberCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardTelephoneNumberCollection 类。表示 VCardTelephoneNumber 对象的集合"
type: docs
weight: 18790
url: /zh/net/aspose.email.personalinfo.vcard/vcardtelephonenumbercollection/
---
## VCardTelephoneNumberCollection class

表示一个 [`VCardTelephoneNumber`](../vcardtelephonenumber/) 对象的集合。

```csharp
public sealed class VCardTelephoneNumberCollection : List<VCardTelephoneNumber>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardTelephoneNumberCollection](vcardtelephonenumbercollection/)() | 默认构造函数。 |

## 备注

该集合保存单个 [`VCardContact`](../vcardcontact/) 的电话号码。

它派生自 List，因此所有列表操作，如 `Add`、`Remove`、`Count` 和索引，均可使用。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardTelephoneNumber number in contact.TelephoneNumbers)
{
    Console.WriteLine(number.TelephoneNumber);
}
```

### 另请参见

* class [VCardTelephoneNumber](../vcardtelephonenumber/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


