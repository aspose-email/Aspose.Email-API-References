---
title: "Класс MapiJournal"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiJournal. Представляет элемент журнала MAPI"
type: docs
weight: 17380
url: /ru/net/aspose.email.mapi/mapijournal/
---
## MapiJournal class

Представляет элемент журнала MAPI.

```csharp
public sealed class MapiJournal : MapiMessageItemBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiJournal](mapijournal/#constructor)() | Инициализирует новый экземпляр класса `MapiJournal`. |
| [MapiJournal](mapijournal/#constructor_1)(string, string, string, string) | Инициализирует новый экземпляр класса `MapiJournal` с указанными деталями. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachments](../../aspose.email.mapi/mapimessageitembase/attachments/) { get; } | Получает вложения элемента. |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | Получает или задает информацию о выставлении счета для элемента. |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | Получает или задает тело элемента в виде простого текста. |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | Получает тело элемента в виде HTML, преобразованное из [`BodyRtf`](../mapimessageitembase/bodyrtf/); пустая строка, если нет RTF‑тела. |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | Получает или задает тело элемента в формате RTF. |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | Получает формат тела: обычный текст, HTML или RTF. |
| [BriefDescription](../../aspose.email.mapi/mapijournal/briefdescription/) { get; set; } | Получает или задаёт краткое описание записанной активности, например `Phone call`. |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | Получает или задает категории элемента. |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | Получает или задает названия компаний, связанных с элементом. |
| [Description](../../aspose.email.mapi/mapijournal/description/) { get; set; } | Получает или задаёт расширенное описание записанной активности. |
| [DocumentStatus](../../aspose.email.mapi/mapijournal/documentstatus/) { get; set; } | Получает или задаёт, что произошло с документом во время активности: распечатано, сохранено, передано или опубликовано. |
| [Duration](../../aspose.email.mapi/mapijournal/duration/) { get; } | Получает продолжительность активности: время от начала до конца. |
| [EndTime](../../aspose.email.mapi/mapijournal/endtime/) { get; set; } | Получает или задаёт время завершения активности. |
| [Flags](../../aspose.email.mapi/mapijournal/flags/) { get; set; } | Получает или задаёт флаги записи журнала. |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | Получает идентификатор элемента на почтовом сервере для элементов, полученных с сервера; `null` в остальных случаях. |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | Получает или задает класс сообщения элемента, например `IPM.Note` для электронного письма. Класс определяет тип элемента. |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | Получает или задает информацию о пробеге элемента. |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | Получает именованные свойства элемента. |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | Получает сопоставление между именованными свойствами и тегами, под которыми они хранятся. |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | Получает поток свойств элемента. |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | Получает или задает получателей элемента. |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | Получает или задает чувствительность элемента: normal, personal, private или confidential. |
| [StartTime](../../aspose.email.mapi/mapijournal/starttime/) { get; set; } | Получает или задаёт время начала активности. |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | Получает или задает тему сообщения. |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | Получает префикс темы, например `RE: ` или `FW: `. |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | Получает подхранилища элемента. |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | Получает тип элемента, определяемый его классом сообщения. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Load](../../aspose.email.mapi/mapijournal/load/#load)(Stream) | Загружает `MapiJournal` из указанного потока. |
| static [Load](../../aspose.email.mapi/mapijournal/load/#load_1)(string) | Загружает `MapiJournal` из указанного файла. |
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
| [GetUnderlyingMessage](../../aspose.email.mapi/mapijournal/getunderlyingmessage/)() | Получает базовый объект MapiMessage. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | Удаляет свойство из элемента, включая его сопоставление именованных свойств. |
| [Save](../../aspose.email.mapi/mapijournal/save/#save)(Stream) | Сохраняет запись журнала в поток в формате MSG. |
| [Save](../../aspose.email.mapi/mapijournal/save/#save_1)(string) | Сохраняет запись журнала в файл в формате MSG. |
| [SaveAsync](../../aspose.email.mapi/mapijournal/saveasync/#saveasync)(Stream, CancellationToken) | Асинхронно сохраняет указанный поток. |
| [SaveAsync](../../aspose.email.mapi/mapijournal/saveasync/#saveasync_1)(string, CancellationToken) | Асинхронно сохраняет указанное имя файла. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | Устанавливает тело элемента в указанном формате. |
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
| static [LoadAsync](../../aspose.email.mapi/mapijournal/loadasync/#loadasync)(Stream, CancellationToken) | Асинхронно загружает `MapiJournal` из указанного потока. |
| static [LoadAsync](../../aspose.email.mapi/mapijournal/loadasync/#loadasync_1)(string, CancellationToken) | Асинхронно загружает `MapiJournal` из указанного файла. |

## Замечания

Этот класс служит оболочкой для [`MapiMessage`](../mapimessage/), упрощая процесс обработки информации журнала из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным журнала и их изменения в сообщении MAPI.

## Примеры

В следующем примере показано, как получить объект `MapiJournal` из [`MapiMessage`](../mapimessage/).

[C#]

```csharp
var msg = MapiMessage.Load("journal.msg");

// Проверьте, является ли загруженное сообщение поддерживаемым типом журнала
if (msg.SupportedType == MapiItemType.Journal)
{
    // Преобразуйте сообщение MAPI в объект MapiJournal
    var mapiJournal = (MapiJournal)msg.ToMapiMessageItem();
    
    // Отобразите некоторую информацию журнала
    Console.WriteLine(mapiJournal.StartTime);
    Console.WriteLine(mapiJournal.Description);           
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("journal.msg")

' Check if the loaded message is a supported journal type
If msg.SupportedType = MapiItemType.Journal Then
    ' Convert the MAPI message to a MapiJournal object
    Dim mapiJournal = DirectCast(msg.ToMapiMessageItem(), MapiJournal)
    
    ' Display some journal info
    Console.WriteLine(mapiJournal.StartTime)
    Console.WriteLine(mapiJournal.Description)
End If
```

### См. также

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


