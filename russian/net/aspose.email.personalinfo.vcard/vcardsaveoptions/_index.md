---
title: "Класс VCardSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardSaveOptions. Представляет параметры сохранения контакта в файл vCard VCF"
type: docs
weight: 18740
url: /ru/net/aspose.email.personalinfo.vcard/vcardsaveoptions/
---
## VCardSaveOptions class

Представляет опции сохранения контакта в файл VCard (VCF).

```csharp
public sealed class VCardSaveOptions : ContactSaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardSaveOptions](vcardsaveoptions/#constructor)() | Инициализирует новый экземпляр класса `VCardSaveOptions` с настройками по умолчанию. |
| [VCardSaveOptions](vcardsaveoptions/#constructor_1)(VCardVersion) | Инициализирует новый экземпляр класса `VCardSaveOptions` для указанной версии, с включёнными расширенными свойствами. |
| [VCardSaveOptions](vcardsaveoptions/#constructor_2)(VCardVersion, bool) | Инициализирует новый экземпляр класса `VCardSaveOptions` для указанной версии. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Default](../../aspose.email.personalinfo.vcard/vcardsaveoptions/default/) { get; } | Возвращает новый экземпляр параметров сохранения по умолчанию: версия vCard 2.1 с включёнными расширенными свойствами. |
| [PreferredTextEncoding](../../aspose.email.personalinfo.vcard/vcardsaveoptions/preferredtextencoding/) { get; set; } | Получает или задаёт кодировку, в которой записывается контакт. |
| [ProductId](../../aspose.email.mapi/contactsaveoptions/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего vCard, записываемый в его свойство `PRODID`. |
| [SaveFormat](../../aspose.email.mapi/contactsaveoptions/saveformat/) { get; } | Получает формат, в который сохраняет этот объект параметров. |
| [UseExtensions](../../aspose.email.personalinfo.vcard/vcardsaveoptions/useextensions/) { get; set; } | Получает или задаёт значение, указывающее, могут ли использоваться расширенные свойства. |
| [Version](../../aspose.email.mapi/contactsaveoptions/version/) { get; set; } | Получает или задает версию vCard для записи. Используется только при сохранении контакта в vCard. |

## Замечания

Параметры определяют, какая версия формата будет записана и включены ли нестандартные расширенные свойства. Передайте экземпляр в [`Save`](../../aspose.email.personalinfo/contact/save/) или в один из методов `Save` класса [`VCardContact`](../vcardcontact/).

Используйте [`Default`](./default/) для обычных настроек: версия 2.1 с включёнными расширенными свойствами.

## Примеры

[C#]

```csharp
// Сохранить как vCard 3.0 без расширенных свойств
var saveOptions = new VCardSaveOptions(VCardVersion.V30, false);
contact.Save("john-doe.vcf", saveOptions);
```

### См. также

* class [ContactSaveOptions](../../aspose.email.mapi/contactsaveoptions/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


