---
title: "Класс VCardContact"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.VCard.VCardContact. Представляет контакт, считанный из файла vCard VCF или записанный в него, с его свойствами, сохранёнными в группах, определённых форматом vCard."
type: docs
weight: 18560
url: /ru/net/aspose.email.personalinfo.vcard/vcardcontact/
---
## VCardContact class

Представляет контакт, считанный из файла vCard (VCF) или записанный в него, со свойствами, сохранёнными в группах, определённых форматом vCard.

```csharp
public sealed class VCardContact
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardContact](vcardcontact/)() | Инициализирует новый пустой экземпляр класса `VCardContact`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [DeliveryAddresses](../../aspose.email.personalinfo.vcard/vcardcontact/deliveryaddresses/) { get; set; } | Получает или задаёт адреса доставки контакта. |
| [Emails](../../aspose.email.personalinfo.vcard/vcardcontact/emails/) { get; set; } | Получает или задаёт электронные адреса контакта. |
| [ExplanatoryInfo](../../aspose.email.personalinfo.vcard/vcardcontact/explanatoryinfo/) { get; set; } | Получает или задаёт пояснительные свойства контакта. |
| [ExtendedProperties](../../aspose.email.personalinfo.vcard/vcardcontact/extendedproperties/) { get; set; } | Получает свойства, которые не определены форматом vCard. |
| [Geo](../../aspose.email.personalinfo.vcard/vcardcontact/geo/) { get; set; } | Получает или задает географическое положение контакта. |
| [IdentificationInfo](../../aspose.email.personalinfo.vcard/vcardcontact/identificationinfo/) { get; set; } | Получает или задает свойства идентификации контакта. |
| [Labels](../../aspose.email.personalinfo.vcard/vcardcontact/labels/) { get; set; } | Получает или задает адреса доставки контакта в виде отформатированного текста. |
| [Mailer](../../aspose.email.personalinfo.vcard/vcardcontact/mailer/) { get; set; } | Получает или задает программу электронной почты, которую использует контакт. |
| [Organization](../../aspose.email.personalinfo.vcard/vcardcontact/organization/) { get; set; } | Получает или задает свойства организации контакта. |
| [Security](../../aspose.email.personalinfo.vcard/vcardcontact/security/) { get; set; } | Получает или задает свойства безопасности контакта. |
| [TelephoneNumbers](../../aspose.email.personalinfo.vcard/vcardcontact/telephonenumbers/) { get; set; } | Получает или задает телефонные номера контакта. |
| [TimeZone](../../aspose.email.personalinfo.vcard/vcardcontact/timezone/) { get; set; } | Получает или задает часовой пояс, в котором находится контакт. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load)(Stream) | Считывает `VCardContact` из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_2)(string) | Считывает `VCardContact` из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_1)(Stream, VCardLoadOptions) | Считывает `VCardContact` из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_3)(string, VCardLoadOptions) | Считывает `VCardContact` из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save)(Stream) | Сохраняет этот `VCardContact` в указанный поток в формате vCard. Поддерживаемая версия vCard: 2.1. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_3)(string) | Сохраняет этот `VCardContact` в файл vCard с параметрами по умолчанию. Поддерживаемая версия vCard: 2.1. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_1)(Stream, ContactSaveFormat) | Сохраняет этот `VCardContact` в указанный поток в заданном формате, используя параметры по умолчанию. Поддерживаемый формат сохранения: vCard. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_2)(Stream, ContactSaveOptions) | Сохраняет этот `VCardContact` в указанный поток, используя заданные параметры сохранения. Поддерживаемые параметры сохранения: [`VCardSaveOptions`](../vcardsaveoptions/). |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_4)(string, ContactSaveFormat) | Сохраняет этот `VCardContact` в указанный файл в заданном формате, используя параметры по умолчанию. Поддерживаемый формат сохранения: vCard. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_5)(string, ContactSaveOptions) | Сохраняет этот `VCardContact` в файл, используя заданные параметры сохранения. Поддерживаемые параметры сохранения: [`VCardSaveOptions`](../vcardsaveoptions/). |
| static [IsMultiContacts](../../aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/#ismulticontacts)(Stream) | Проверяет, содержит ли указанный поток более одного контакта. |
| static [IsMultiContacts](../../aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/#ismulticontacts_1)(string) | Проверяет, содержит ли указанный файл более одного контакта. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple)(Stream) | Считывает каждый контакт из потока, содержащего несколько контактов. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_2)(string) | Считывает каждый контакт из файла vCard, содержащего несколько контактов. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_1)(Stream, VCardLoadOptions) | Считывает каждый контакт из потока, содержащего несколько контактов, с заданными параметрами. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_3)(string, VCardLoadOptions) | Считывает каждый контакт из файла vCard, содержащего несколько контактов, с заданными параметрами. |
| static [LoadAsMultipleAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/#loadasmultipleasync)(Stream, VCardLoadOptions, CancellationToken) | Считывает каждый контакт из потока, содержащего несколько контактов. |
| static [LoadAsMultipleAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/#loadasmultipleasync_1)(string, VCardLoadOptions, CancellationToken) | Считывает каждый контакт из файла vCard, содержащего несколько контактов. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_1)(Stream, CancellationToken) | Считывает `VCardContact` из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_3)(string, CancellationToken) | Считывает `VCardContact` из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync)(Stream, VCardLoadOptions, CancellationToken) | Считывает `VCardContact` из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_2)(string, VCardLoadOptions, CancellationToken) | Считывает `VCardContact` из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0. |

## Замечания

В отличие от [`Contact`](../../aspose.email.personalinfo/contact/), который предоставляет один плоский набор свойств, этот класс отражает структуру файла: имена и фотография находятся в [`IdentificationInfo`](./identificationinfo/), работодатель — в [`Organization`](./organization/), заметки и веб‑сайты — в [`ExplanatoryInfo`](./explanatoryinfo/), а открытый ключ — в [`Security`](./security/). Используйте его, когда важны сами свойства vCard; используйте [`Contact`](../../aspose.email.personalinfo/contact/) для повседневной работы с данными контакта.

Считайте файл с помощью [`Load`](./load/), или с помощью [`LoadAsMultiple`](./loadasmultiple/) для файла, содержащего несколько контактов — [`IsMultiContacts`](./ismulticontacts/) указывает, какой из двух методов использовать. Запишите контакт обратно с помощью [`Save`](./save/), передавая [`VCardSaveOptions`](../vcardsaveoptions/) для выбора версии.

## Примеры

В этом примере считывается vCard, изменяется деталь и сохраняется как vCard 3.0.

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.IdentificationInfo.DisplayName);
contact.Organization.Title = "Senior Software Developer";

contact.Save("john-doe-v3.vcf", new VCardSaveOptions(VCardVersion.V30));
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


