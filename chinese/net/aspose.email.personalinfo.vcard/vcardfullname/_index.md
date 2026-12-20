---
title: "类 VCardFullName"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardFullName 类。表示 vCard N 结构化名称属性，即联系人姓名的各部分拆分"
type: docs
weight: 18640
url: /zh/net/aspose.email.personalinfo.vcard/vcardfullname/
---
## VCardFullName class

表示 vCard (N) 的结构化名称属性：将联系人的姓名拆分为各部分。

```csharp
public sealed class VCardFullName : VCardHeaderInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardFullName](vcardfullname/)() | 初始化 `VCardFullName` 类的新实例，所有部分均未设置。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [FamilyName](../../aspose.email.personalinfo.vcard/vcardfullname/familyname/) { get; set; } | 获取或设置联系人的姓氏。 |
| [GivenName](../../aspose.email.personalinfo.vcard/vcardfullname/givenname/) { get; set; } | 获取或设置联系人的名字。 |
| [HonorificPostfixes](../../aspose.email.personalinfo.vcard/vcardfullname/honorificpostfixes/) { get; set; } | 获取或设置联系人的敬称后缀。 |
| [HonorificPrefixes](../../aspose.email.personalinfo.vcard/vcardfullname/honorificprefixes/) { get; set; } | 获取或设置联系人的敬称前缀。 |
| [MiddleName](../../aspose.email.personalinfo.vcard/vcardfullname/middlename/) { get; set; } | 获取或设置联系人的中间名。 |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | 获取属性的参数。 |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | 获取或设置属性的值是存储在 vCard 中还是引用自 vCard。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.personalinfo.vcard/vcardfullname/tostring/)() | 返回表示当前对象的字符串。 |

## 备注

联系人的姓名存储在[`FullName`](../vcardidentificationinfo/fullname/)。如果需要以单个字符串形式、可直接显示给用户的相同姓名，请参阅[`DisplayName`](../vcardidentificationinfo/displayname/)。

每个部分都是可选的，因此 vCard 可以仅包含姓氏。

## 示例

[C#]

```csharp
var name = new VCardFullName();
name.HonorificPrefixes = "Dr.";
name.GivenName = "John";
name.MiddleName = "Michael";
name.FamilyName = "Doe";
name.HonorificPostfixes = "Jr.";
```

### 另请参见

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


