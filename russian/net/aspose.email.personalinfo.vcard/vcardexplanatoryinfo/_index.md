---
title: "Класс VCardExplanatoryInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardExplanatoryInfo. Представляет пояснительные свойства vCard: заметки и категории, описывающие контакт, веб‑сайты и звук, принадлежащие ему, а также учетные детали самого vCard."
type: docs
weight: 18630
url: /ru/net/aspose.email.personalinfo.vcard/vcardexplanatoryinfo/
---
## VCardExplanatoryInfo class

Представляет пояснительные свойства vCard: заметки и категории, описывающие контакт, веб‑сайты и звук, принадлежащие ему, а также учетные детали самого vCard.

```csharp
public sealed class VCardExplanatoryInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardExplanatoryInfo](vcardexplanatoryinfo/)() | Инициализирует новый экземпляр класса `VCardExplanatoryInfo` с пустыми коллекциями категорий и URL. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Categories](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/categories/) { get; set; } | Получает категории, к которым относится контакт. |
| [FbUrl](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/fburl/) { get; set; } | Получает или задает адрес, из которого можно прочитать информацию о занятости/свободном времени контакта. |
| [Note](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/note/) { get; set; } | Получает или задает свободные текстовые замечания о контакте. |
| [ProdId](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/prodid/) { get; set; } | Получает или задает идентификатор продукта, создавшего vCard. |
| [Revision](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/revision/) { get; set; } | Получает или задает время последнего изменения vCard. |
| [SortString](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/sortstring/) { get; set; } | Получает или задает строку, по которой сортировать контакт. |
| [Sound](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/sound/) { get; set; } | Получает или задает звук vCard, который обычно содержит произношение имени контакта. |
| [Uid](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/uid/) { get; set; } | Получает или задает глобальный уникальный идентификатор контакта. |
| [Urls](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/urls/) { get; set; } | Получает адреса веб‑сайтов контакта. |
| [Version](../../aspose.email.personalinfo.vcard/vcardexplanatoryinfo/version/) { get; } | Получает версию формата vCard, из которого был прочитан контакт. |

## Замечания

Эта группа доступна через [`ExplanatoryInfo`](../vcardcontact/explanatoryinfo/). Она собирает свойства vCard CATEGORIES, NOTE, PRODID, REV, SORT-STRING, SOUND, UID, FBURL, URL и VERSION.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.ExplanatoryInfo.Version);
Console.WriteLine(contact.ExplanatoryInfo.Note);
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


