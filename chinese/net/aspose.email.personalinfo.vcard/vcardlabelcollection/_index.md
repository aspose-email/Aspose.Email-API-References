---
title: "类 VCardLabelCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardLabelCollection 类。表示 VCardLabel 对象的集合"
type: docs
weight: 18690
url: /zh/net/aspose.email.personalinfo.vcard/vcardlabelcollection/
---
## VCardLabelCollection class

表示一个 [`VCardLabel`](../vcardlabel/) 对象的集合。

```csharp
public sealed class VCardLabelCollection : List<VCardLabel>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardLabelCollection](vcardlabelcollection/)() | 默认构造函数。 |

## 备注

该集合保存单个 [`VCardContact`](../vcardcontact/) 的格式化送达地址。

它派生自 List，因此所有列表操作，如 `Add`、`Remove`、`Count` 和索引，均可使用。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
foreach (VCardLabel label in contact.Labels)
{
    Console.WriteLine(label.Address);
}
```

### 另请参见

* class [VCardLabel](../vcardlabel/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


