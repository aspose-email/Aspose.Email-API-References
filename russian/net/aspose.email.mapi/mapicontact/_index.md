---
title: "Класс MapiContact"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiContact. Представляет элемент контакта MAPI"
type: docs
weight: 17110
url: /ru/net/aspose.email.mapi/mapicontact/
---
## MapiContact class

Представляет элемент контакта MAPI.

```csharp
public sealed class MapiContact : MapiMessageItemBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiContact](mapicontact/#constructor)() | Инициализирует новый экземпляр класса `MapiContact`. |
| [MapiContact](mapicontact/#constructor_1)(string, string) | Инициализирует новый экземпляр класса `MapiContact` с указанными деталями. |
| [MapiContact](mapicontact/#constructor_2)(string, string, string) | Инициализирует новый экземпляр класса `MapiContact` с указанными деталями. |
| [MapiContact](mapicontact/#constructor_3)(string, string, string, string) | Инициализирует новый экземпляр класса `MapiContact` с указанными деталями. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachments](../../aspose.email.mapi/mapicontact/attachments/) { get; } | Получает вложения контакта. |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | Получает или задает информацию о выставлении счета для элемента. |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | Получает или задает тело элемента в виде простого текста. |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | Получает тело элемента в виде HTML, преобразованное из [`BodyRtf`](../mapimessageitembase/bodyrtf/); пустая строка, если нет RTF‑тела. |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | Получает или задает тело элемента в формате RTF. |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | Получает формат тела: обычный текст, HTML или RTF. |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | Получает или задает категории элемента. |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | Получает или задает названия компаний, связанных с элементом. |
| [ElectronicAddresses](../../aspose.email.mapi/mapicontact/electronicaddresses/) { get; set; } | Получает или задает адреса электронной почты (до трех) и номера факсов (до трех) контакта. |
| [Events](../../aspose.email.mapi/mapicontact/events/) { get; set; } | Получает или задает даты, связанные с контактом: день рождения и годовщину. |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | Получает идентификатор элемента на почтовом сервере для элементов, полученных с сервера; `null` в остальных случаях. |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | Получает или задает класс сообщения элемента, например `IPM.Note` для электронного письма. Класс определяет тип элемента. |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | Получает или задает информацию о пробеге элемента. |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | Получает именованные свойства элемента. |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | Получает сопоставление между именованными свойствами и тегами, под которыми они хранятся. |
| [NameInfo](../../aspose.email.mapi/mapicontact/nameinfo/) { get; set; } | Получает или задает имя контакта: имя, фамилия, титул и т.д. |
| [OtherFields](../../aspose.email.mapi/mapicontact/otherfields/) { get; set; } | Получает или задает другие поля контакта: напоминание, конфиденциальность, журналирование и пользовательские поля. |
| [PersonalInfo](../../aspose.email.mapi/mapicontact/personalinfo/) { get; set; } | Получает или задает личные данные контакта, такие как веб‑страницы, супруг(а), дети, хобби и заметки. |
| [Photo](../../aspose.email.mapi/mapicontact/photo/) { get; set; } | Получает или задает фотографию контакта. |
| [PhysicalAddresses](../../aspose.email.mapi/mapicontact/physicaladdresses/) { get; set; } | Получает или задает почтовые адреса контакта: домашний, рабочий и другие. Один из них может быть отмечен как почтовый адрес. |
| [ProductId](../../aspose.email.mapi/mapicontact/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего контакт. |
| [ProfessionalInfo](../../aspose.email.mapi/mapicontact/professionalinfo/) { get; set; } | Получает или задает профессиональные данные контакта: компания, должность, отдел, руководитель и т.д. |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | Получает поток свойств элемента. |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | Получает или задает получателей элемента. |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | Получает или задает чувствительность элемента: normal, personal, private или confidential. |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | Получает или задает тему сообщения. |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | Получает префикс темы, например `RE: ` или `FW: `. |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | Получает подхранилища элемента. |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | Получает тип элемента, определяемый его классом сообщения. |
| [Telephones](../../aspose.email.mapi/mapicontact/telephones/) { get; set; } | Получает или задает телефонные номера контакта. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard)(Stream) | Загружает контакт из потока, содержащего vCard. Поддерживаются версии vCard 2.1 и 3.0. |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard_3)(string) | Загружает контакт из файла vCard. Поддерживаются версии vCard 2.1 и 3.0. |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard_1)(Stream, VCardLoadOptions) | Загружает контакт из потока, содержащего vCard. Поддерживаются версии vCard 2.1 и 3.0. |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard_4)(string, VCardLoadOptions) | Загружает контакт из файла vCard. Поддерживаются версии vCard 2.1 и 3.0. |
| static [Load](../../aspose.email.mapi/mapicontact/load/#load)(Stream) | Загружает `MapiContact` из указанного потока. |
| static [Load](../../aspose.email.mapi/mapicontact/load/#load_1)(string) | Загружает `MapiContact` из указанного файла. |
| virtual [Dispose](../../aspose.email.mapi/mapimessageitembase/dispose/)() | Освобождает ресурсы, используемые элементом. |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | Получает MAPI‑свойство элемента по его дескриптору. |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | Получает значение свойства как Boolean. |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | Получает значение свойства как массив байтов. |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | Получает значение свойства как дату и время. |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | Получает значение свойства как 32‑битное целое число. |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | Получает значение свойства как 64‑битное целое число. |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | Получает значение свойства как 16‑битное целое число. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | Получает значение свойства как строку. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [GetUnderlyingMessage](../../aspose.email.mapi/mapicontact/getunderlyingmessage/)() | Получает базовый объект MapiMessage. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | Удаляет свойство из элемента, включая его сопоставление именованных свойств. |
| [Save](../../aspose.email.mapi/mapicontact/save/#save)(Stream) | Сохраняет контакт в поток в формате vCard 2.1. |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_3)(string) | Сохраняет контакт в файл vCard 2.1. |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_1)(Stream, ContactSaveFormat) | Сохраняет контакт в поток в указанном формате с параметрами по умолчанию. |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_2)(Stream, ContactSaveOptions) | Сохраняет контакт в поток с указанными параметрами. |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_4)(string, ContactSaveFormat) | Сохраняет контакт в файл в указанном формате с параметрами по умолчанию. |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_5)(string, ContactSaveOptions) | Сохраняет контакт в файл с указанными параметрами. |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_2)(Stream, CancellationToken) | Асинхронно сохраняет этот `MapiContact` в указанный поток. Поддерживаемый формат сохранения — vCard. |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_5)(string, CancellationToken) | Асинхронно сохраняет этот `MapiContact` в файл vCard с параметрами по умолчанию. Поддерживаемая версия vCard — 2.1. |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync)(Stream, ContactSaveFormat, CancellationToken) | Асинхронно сохраняет этот `MapiContact` в указанный поток в формате vCard. Поддерживаемая версия vCard — 2.1. |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_1)(Stream, ContactSaveOptions, CancellationToken) | Сохраняет этот `MapiContact` в указанный поток, используя заданные параметры сохранения асинхронно. Поддерживаемые параметры сохранения: [`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/) |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_3)(string, ContactSaveFormat, CancellationToken) | Сохраняет этот `MapiContact` в указанный файл в определённом формате, используя параметры по умолчанию, асинхронно. Поддерживаемый формат сохранения — vCard. |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_4)(string, ContactSaveOptions, CancellationToken) | Сохраняет этот `MapiContact` в файл, используя указанные параметры сохранения асинхронно. Поддерживаемые параметры сохранения: [`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/) |
| override [SetBodyContent](../../aspose.email.mapi/mapicontact/setbodycontent/#setbodycontent)(string, BodyContentType) | Устанавливает содержимое тела. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | Устанавливает тело элемента в указанном формате, при необходимости сжимая его. |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | Устанавливает тело элемента в формате RTF, при необходимости сжимая его. |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | Устанавливает флаги сообщения, такие как прочитано или неотправлено. |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | Добавляет свойство или заменяет свойство с тем же тегом. |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | Устанавливает значение свойства MAPI элемента. |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | Получает значение свойства как массив байтов. |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | Получает значение свойства как дату и время, если свойство существует. |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | Получает значение свойства как 32‑битное целое число, если свойство существует. |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | Получает значение свойства как 64‑битное целое число, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | Получает значение свойства как строку. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | Получает значение свойства как строку, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей. |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync_2)(Stream, CancellationToken) | Читает `MapiContact` из указанного потока, содержащего vCard, асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0 |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync_5)(string, CancellationToken) | Читает `MapiContact` из указанного файла vCard асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0 |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync)(Stream, VCardLoadOptions, CancellationToken) | Читает `MapiContact` из указанного потока, содержащего vCard, асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0 |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync_3)(string, VCardLoadOptions, CancellationToken) | Читает `MapiContact` из указанного файла vCard асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0 |
| static [LoadAsync](../../aspose.email.mapi/mapicontact/loadasync/#loadasync)(Stream, CancellationToken) | Загружает `MapiContact` из указанного потока асинхронно. |
| static [LoadAsync](../../aspose.email.mapi/mapicontact/loadasync/#loadasync_1)(string, CancellationToken) | Загружает `MapiContact` из указанного файла асинхронно. |

## Замечания

Этот класс служит оболочкой для [`MapiMessage`](../mapimessage/), упрощая процесс работы с контактной информацией из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным контактов и их изменения внутри сообщения MAPI.

## Примеры

Следующий пример демонстрирует, как получить объект MapiContact из MapiMessage.

[C#]

```csharp
var msg = MapiMessage.Load("contact.msg");

// Проверьте, является ли загруженное сообщение поддерживаемым типом контакта
if (msg.SupportedType == MapiItemType.Contact)
{
    // Преобразуйте сообщение MAPI в объект MapiContact
    var mapiContact = (MapiContact)msg.ToMapiMessageItem();
    
    // Отобразите некоторую информацию о контакте
    Console.WriteLine(mapiContact.NameInfo.DisplayName);
    Console.WriteLine(mapiContact.ElectronicAddresses.Email1.EmailAddress);
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("contact.msg")

' Check if the loaded message is a supported contact type
If msg.SupportedType = MapiItemType.Contact Then
    ' Convert the MAPI message to a MapiContact object
    Dim mapiContact = DirectCast(msg.ToMapiMessageItem(), MapiContact)
    
    ' Display some contact info
    Console.WriteLine(mapiContact.NameInfo.DisplayName)
    Console.WriteLine(mapiContact.ElectronicAddresses.Email1.EmailAddress)
End If
```

### См. также

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


