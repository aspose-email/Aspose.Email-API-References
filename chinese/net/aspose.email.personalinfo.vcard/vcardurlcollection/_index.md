---
title: "类 VCardUrlCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardUrlCollection 类。表示 VCardUrl 对象的集合"
type: docs
weight: 18820
url: /zh/net/aspose.email.personalinfo.vcard/vcardurlcollection/
---
## VCardUrlCollection class

表示一个 [`VCardUrl`](../vcardurl/) 对象的集合。

```csharp
public sealed class VCardUrlCollection : List<VCardUrl>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardUrlCollection](vcardurlcollection/)() | 默认构造函数。 |

## 备注

该集合保存单个 [`VCardContact`](../vcardcontact/) 的网站地址。

它派生自 List，因此所有列表操作，如 `Add`、`Remove`、`Count` 和索引，均可使用。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardUrl url in contact.ExplanatoryInfo.Urls)
{
    Console.WriteLine(url.Url);
}
```

### 另请参见

* class [VCardUrl](../vcardurl/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


