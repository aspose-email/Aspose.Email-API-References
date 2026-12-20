---
title: "Класс VCardEmail"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardEmail класс. Представляет свойство электронной почты vCard EMAIL."
type: docs
weight: 18600
url: /ru/net/aspose.email.personalinfo.vcard/vcardemail/
---
## VCardEmail class

Представляет свойство email vCard (EMAIL).

```csharp
public sealed class VCardEmail : VCardHeaderInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardEmail](vcardemail/)() | Инициализирует новый экземпляр класса `VCardEmail` без адреса и без типа. |

## Свойства

| Имя | Описание |
| --- | --- |
| [EmailAddress](../../aspose.email.personalinfo.vcard/vcardemail/emailaddress/) { get; set; } | Получает или задает адрес электронной почты. |
| [EmailType](../../aspose.email.personalinfo.vcard/vcardemail/emailtype/) { get; set; } | Получает или задает тип адреса электронной почты. |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | Получает параметры свойства. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | Получает или задает, хранится ли значение свойства в vCard или ссылается на него. |

## Замечания

Адреса электронной почты контакта хранятся в [`Emails`](../vcardcontact/emails/). Установите [`EmailType`](./emailtype/), чтобы указать тип адреса; значение может комбинировать несколько типов.

## Примеры

[C#]

```csharp
var email = new VCardEmail();
email.EmailAddress = "john.doe@company.com";
email.EmailType = VCardEmailType.INTERNET | VCardEmailType.PREF;
```

### См. также

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


