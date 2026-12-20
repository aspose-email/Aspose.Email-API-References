---
title: "类 VCardEmailCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardEmailCollection 类。表示 VCardEmail 对象的集合"
type: docs
weight: 18610
url: /zh/net/aspose.email.personalinfo.vcard/vcardemailcollection/
---
## VCardEmailCollection class

表示一个 [`VCardEmail`](../vcardemail/) 对象的集合。

```csharp
public sealed class VCardEmailCollection : List<VCardEmail>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardEmailCollection](vcardemailcollection/)() | 默认构造函数。 |

## 备注

该集合保存单个 [`VCardContact`](../vcardcontact/) 的电子邮件地址。

它派生自 List，因此所有列表操作，如 `Add`、`Remove`、`Count` 和索引，均可使用。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardEmail email in contact.Emails)
{
    Console.WriteLine(email.EmailAddress);
}
```

### 另请参见

* class [VCardEmail](../vcardemail/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


