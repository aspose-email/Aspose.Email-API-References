---
title: "Класс VCardIdentificationInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardIdentificationInfo. Представляет свойства идентификации vCard: имена контакта, их псевдоним, их фотографию и личные даты."
type: docs
weight: 18670
url: /ru/net/aspose.email.personalinfo.vcard/vcardidentificationinfo/
---
## VCardIdentificationInfo class

Представляет свойства идентификации VCard: имена контакта, их псевдоним, фотографию и личные даты.

```csharp
public sealed class VCardIdentificationInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardIdentificationInfo](vcardidentificationinfo/)() | Инициализирует новый экземпляр класса `VCardIdentificationInfo` без имени и без фотографии. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Anniversary](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/anniversary/) { get; set; } | Получает или задает годовщину контакта. |
| [Birthday](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/birthday/) { get; set; } | Получает или задаёт дату рождения контакта. |
| [DisplayName](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/displayname/) { get; set; } | Получает или задает отображаемое имя контакта. |
| [FullName](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/fullname/) { get; set; } | Получает или задает структурированное имя контакта. |
| [Gender](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/gender/) { get; set; } | Получает или задает пол контакта. |
| [Nickname](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/nickname/) { get; set; } | Получает или задает псевдоним контакта. |
| [Photo](../../aspose.email.personalinfo.vcard/vcardidentificationinfo/photo/) { get; set; } | Получает или задает фотографию контакта. |

## Замечания

Эта группа доступна через [`IdentificationInfo`](../vcardcontact/identificationinfo/). Она собирает свойства vCard N, FN, NICKNAME, BDAY, ANNIVERSARY, PHOTO и GENDER.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.IdentificationInfo.DisplayName);
Console.WriteLine(contact.IdentificationInfo.FullName.FamilyName);
Console.WriteLine(contact.IdentificationInfo.Birthday.ToShortDateString());
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


