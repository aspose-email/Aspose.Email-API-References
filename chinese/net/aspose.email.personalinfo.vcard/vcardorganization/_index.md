---
title: "类 VCardOrganization"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardOrganization 类。表示 vCard 中组织属性，包括联系人工作的单位、他们在那里的职责以及代表他们行事的人。"
type: docs
weight: 18710
url: /zh/net/aspose.email.personalinfo.vcard/vcardorganization/
---
## VCardOrganization class

表示 vCard 的组织属性：联系人所在的工作单位、其职责以及代表其行事的人。

```csharp
public sealed class VCardOrganization
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardOrganization](vcardorganization/)() | 初始化 `VCardOrganization` 类的新实例，未设置组织。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Agent](../../aspose.email.personalinfo.vcard/vcardorganization/agent/) { get; set; } | 获取或设置代表联系人的人员。 |
| [Departments](../../aspose.email.personalinfo.vcard/vcardorganization/departments/) { get; set; } | 获取联系人所属组织内的单位。 |
| [Logo](../../aspose.email.personalinfo.vcard/vcardorganization/logo/) { get; set; } | 获取或设置组织的徽标。 |
| [Organization](../../aspose.email.personalinfo.vcard/vcardorganization/organization/) { get; set; } | 获取或设置联系人所在组织的名称。 |
| [Role](../../aspose.email.personalinfo.vcard/vcardorganization/role/) { get; set; } | 获取或设置联系人在组织中的角色。 |
| [Title](../../aspose.email.personalinfo.vcard/vcardorganization/title/) { get; set; } | 获取或设置联系人的职务。 |

## 备注

此组通过[`Organization`](../vcardcontact/organization/)访问。它收集 vCard 属性 ORG、TITLE、ROLE、LOGO 和 AGENT。

## 示例

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.Organization.Organization);
Console.WriteLine(contact.Organization.Title);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


