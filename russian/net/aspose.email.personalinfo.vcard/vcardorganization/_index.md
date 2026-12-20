---
title: "Класс VCardOrganization"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardOrganization. Представляет свойства организации vCard, где работает контакт, чем он там занимается и кто действует от его имени."
type: docs
weight: 18710
url: /ru/net/aspose.email.personalinfo.vcard/vcardorganization/
---
## VCardOrganization class

Представляет свойства организации VCard: где работает контакт, чем он занимается и кто действует от его имени.

```csharp
public sealed class VCardOrganization
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardOrganization](vcardorganization/)() | Инициализирует новый экземпляр класса `VCardOrganization` без установленной организации. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Agent](../../aspose.email.personalinfo.vcard/vcardorganization/agent/) { get; set; } | Получает или задаёт лицо, действующее от имени контакта. |
| [Departments](../../aspose.email.personalinfo.vcard/vcardorganization/departments/) { get; set; } | Получает подразделения внутри организации, к которой принадлежит контакт. |
| [Logo](../../aspose.email.personalinfo.vcard/vcardorganization/logo/) { get; set; } | Получает или задаёт логотип организации. |
| [Organization](../../aspose.email.personalinfo.vcard/vcardorganization/organization/) { get; set; } | Получает или задаёт название организации, в которой работает контакт. |
| [Role](../../aspose.email.personalinfo.vcard/vcardorganization/role/) { get; set; } | Получает или задаёт роль, которую контакт играет в организации. |
| [Title](../../aspose.email.personalinfo.vcard/vcardorganization/title/) { get; set; } | Получает или задаёт должность контакта. |

## Замечания

Эта группа доступна через [`Organization`](../vcardcontact/organization/). Она собирает свойства vCard ORG, TITLE, ROLE, LOGO и AGENT.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.Organization.Organization);
Console.WriteLine(contact.Organization.Title);
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


