---
title: "Класс MapiCalendar"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendar. Представляет элемент календаря Outlook — назначение или встречу"
type: docs
weight: 16820
url: /ru/net/aspose.email.mapi/mapicalendar/
---
## MapiCalendar class

Представляет элемент календаря Outlook: встречу или совещание.

```csharp
public sealed class MapiCalendar : MapiMessageItemBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiCalendar](mapicalendar/#constructor)() | Инициализирует новый экземпляр класса `MapiCalendar`. |
| [MapiCalendar](mapicalendar/#constructor_1)(string, string, string, DateTime, DateTime) | Инициализирует новый экземпляр класса `MapiCalendar`, представляющий назначение. |
| [MapiCalendar](mapicalendar/#constructor_2)(string, string, string, DateTime, DateTime, MapiElectronicAddress, MapiRecipientCollection) | Инициализирует новый экземпляр класса `MapiCalendar`, представляющий встречу. |
| [MapiCalendar](mapicalendar/#constructor_3)(string, string, string, DateTime, DateTime, string, MapiRecipientCollection) | Инициализирует новый экземпляр класса `MapiCalendar`, представляющий встречу. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AppointmentCounterProposal](../../aspose.email.mapi/mapicalendar/appointmentcounterproposal/) { get; set; } | Получает или задает значение, указывающее, предлагает ли ответ на встречу новое время для встречи. |
| [Attachments](../../aspose.email.mapi/mapicalendar/attachments/) { get; } | Получает вложения элемента календаря. |
| [Attendees](../../aspose.email.mapi/mapicalendar/attendees/) { get; set; } | Получает или задает участников встречи. |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | Получает или задает информацию о выставлении счета для элемента. |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | Получает или задает тело элемента в виде простого текста. |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | Получает тело элемента в виде HTML, преобразованное из [`BodyRtf`](../mapimessageitembase/bodyrtf/); пустая строка, если нет RTF‑тела. |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | Получает или задает тело элемента в формате RTF. |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | Получает формат тела: обычный текст, HTML или RTF. |
| [BusyStatus](../../aspose.email.mapi/mapicalendar/busystatus/) { get; set; } | Получает или задает, как время события отображается в календаре: свободно, предполагаемо, занято или вне офиса. |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | Получает или задает категории элемента. |
| [ClientIntent](../../aspose.email.mapi/mapicalendar/clientintent/) { get; set; } | Получает или задает действия, выполненные пользователем по встрече. |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | Получает или задает названия компаний, связанных с элементом. |
| [EndDate](../../aspose.email.mapi/mapicalendar/enddate/) { get; set; } | Получает или задает дату и время окончания события. Возвращает `DateTime.MinValue`, если дата не установлена. |
| [EndDateTimeZone](../../aspose.email.mapi/mapicalendar/enddatetimezone/) { get; set; } | Получает или задает часовой пояс [`EndDate`](./enddate/). |
| [IsAllDay](../../aspose.email.mapi/mapicalendar/isallday/) { get; set; } | Получает или задает значение, указывающее, длится ли событие весь день. |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | Получает идентификатор элемента на почтовом сервере для элементов, полученных с сервера; `null` в остальных случаях. |
| [KeyWords](../../aspose.email.mapi/mapicalendar/keywords/) { get; set; } | Получает или задает категории элемента календаря. |
| [Location](../../aspose.email.mapi/mapicalendar/location/) { get; set; } | Получает или задаёт местоположение события. |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | Получает или задает класс сообщения элемента, например `IPM.Note` для электронного письма. Класс определяет тип элемента. |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | Получает или задает информацию о пробеге элемента. |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | Получает именованные свойства элемента. |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | Получает сопоставление между именованными свойствами и тегами, под которыми они хранятся. |
| [Organizer](../../aspose.email.mapi/mapicalendar/organizer/) { get; set; } | Получает или задает организатора встречи. |
| [ProductId](../../aspose.email.mapi/mapicalendar/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего элемент календаря. |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | Получает поток свойств элемента. |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | Получает или задает получателей элемента. |
| [Recurrence](../../aspose.email.mapi/mapicalendar/recurrence/) { get; set; } | Получает или задает повторяемость события; `null` для одиночного события. |
| [ReminderDelta](../../aspose.email.mapi/mapicalendar/reminderdelta/) { get; set; } | Получает или задает, за сколько минут до начала события должно сработать напоминание. |
| [ReminderFileParameter](../../aspose.email.mapi/mapicalendar/reminderfileparameter/) { get; set; } | Получает или задает полный путь к звуковому файлу, который воспроизводится, когда наступает напоминание. |
| [ReminderSet](../../aspose.email.mapi/mapicalendar/reminderset/) { get; set; } | Получает или задает значение, указывающее, установлено ли напоминание. |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | Получает или задает чувствительность элемента: normal, personal, private или confidential. |
| [Sequence](../../aspose.email.mapi/mapicalendar/sequence/) { get; set; } | Получает или задает номер последовательности встречи, который увеличивается каждый раз, когда организатор отправляет обновление. |
| [StartDate](../../aspose.email.mapi/mapicalendar/startdate/) { get; set; } | Получает или задает дату и время начала события. Возвращает `DateTime.MinValue`, если дата не установлена. |
| [StartDateTimeZone](../../aspose.email.mapi/mapicalendar/startdatetimezone/) { get; set; } | Получает или задает часовой пояс [`StartDate`](./startdate/). |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | Получает или задает тему сообщения. |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | Получает префикс темы, например `RE: ` или `FW: `. |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | Получает подхранилища элемента. |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | Получает тип элемента, определяемый его классом сообщения. |
| [Uid](../../aspose.email.mapi/mapicalendar/uid/) { get; set; } | Получает или задает уникальный идентификатор события, который связывает запрос на встречу, его обновления и ответы. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics)(Stream) | Создает экземпляр `MapiCalendar` из указанного потока. |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics_2)(string) | Создает экземпляр `MapiCalendar` из указанного файла .ics. |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics_1)(Stream, bool) | Создает экземпляр `MapiCalendar` из указанного потока. |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics_3)(string, bool) | Создает экземпляр `MapiCalendar` из указанного файла .ics. |
| static [Load](../../aspose.email.mapi/mapicalendar/load/#load)(Stream) | Загружает `MapiCalendar` из указанного потока. |
| static [Load](../../aspose.email.mapi/mapicalendar/load/#load_1)(string) | Загружает `MapiCalendar` из указанного файла. |
| override [Dispose](../../aspose.email.mapi/mapicalendar/dispose/)() | Освобождает все ресурсы, используемые элементом календаря. |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | Получает MAPI‑свойство элемента по его дескриптору. |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | Получает значение свойства как Boolean. |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | Получает значение свойства как массив байтов. |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | Получает значение свойства как дату и время. |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | Получает значение свойства как 32‑битное целое число. |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | Получает значение свойства как 64‑битное целое число. |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | Получает значение свойства как 16‑битное целое число. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | Получает значение свойства как строку. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [GetUnderlyingMessage](../../aspose.email.mapi/mapicalendar/getunderlyingmessage/)() | Получает базовый объект MapiMessage. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | Удаляет свойство из элемента, включая его сопоставление именованных свойств. |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save)(Stream) | Сохраняет элемент календаря в поток в формате iCalendar с параметрами по умолчанию. |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_3)(string) | Сохраняет элемент календаря в файл iCalendar (.ics) с параметрами по умолчанию. |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_1)(Stream, AppointmentSaveFormat) | Сохраняет элемент календаря в поток в указанном формате с параметрами по умолчанию. |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_2)(Stream, MapiCalendarSaveOptions) | Сохраняет элемент календаря в поток с указанными параметрами. |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_4)(string, AppointmentSaveFormat) | Сохраняет элемент календаря в файл в указанном формате с параметрами по умолчанию. |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_5)(string, MapiCalendarSaveOptions) | Сохраняет элемент календаря в файл с указанными параметрами. |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_2)(Stream, CancellationToken) | Асинхронно сохраняет объект календаря в файл в формате iCalendar, используя параметры сохранения по умолчанию. |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_5)(string, CancellationToken) | Асинхронно сохраняет объект календаря в файл в формате iCalendar, используя параметры сохранения по умолчанию. |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync)(Stream, AppointmentSaveFormat, CancellationToken) | Асинхронно сохраняет объект календаря в поток в указанном формате, используя параметры сохранения по умолчанию. |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_1)(Stream, MapiCalendarSaveOptions, CancellationToken) | Асинхронно сохраняет календарь в поток с указанными параметрами сохранения. |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_3)(string, AppointmentSaveFormat, CancellationToken) | Асинхронно сохраняет объект календаря в файл в указанном формате, используя параметры сохранения по умолчанию. |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_4)(string, MapiCalendarSaveOptions, CancellationToken) | Асинхронно сохраняет календарь в файл с указанными параметрами сохранения. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | Устанавливает тело элемента в указанном формате. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | Устанавливает тело элемента в указанном формате, при необходимости сжимая его. |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | Устанавливает тело элемента в формате RTF, при необходимости сжимая его. |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | Устанавливает флаги сообщения, такие как прочитано или неотправлено. |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | Добавляет свойство или заменяет свойство с тем же тегом. |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | Устанавливает значение свойства MAPI элемента. |
| [SetStateForced](../../aspose.email.mapi/mapicalendar/setstateforced/)(MapiCalendarState) | Устанавливает состояние объекта календаря, переопределяя любое поведение по умолчанию. |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | Получает значение свойства как массив байтов. |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | Получает значение свойства как дату и время, если свойство существует. |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | Получает значение свойства как 32‑битное целое число, если свойство существует. |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | Получает значение свойства как 64‑битное целое число, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | Получает значение свойства как строку. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | Получает значение свойства как строку, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей. |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync_1)(Stream, CancellationToken) | Создает экземпляр `MapiCalendar` из указанного потока асинхронно. |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync_3)(string, CancellationToken) | Создает экземпляр `MapiCalendar` из указанного .ics файла асинхронно. |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync)(Stream, bool, CancellationToken) | Создает экземпляр `MapiCalendar` из указанного потока асинхронно. |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync_2)(string, bool, CancellationToken) | Создает экземпляр `MapiCalendar` из указанного .ics файла асинхронно. |
| static [LoadAsync](../../aspose.email.mapi/mapicalendar/loadasync/#loadasync)(Stream, CancellationToken) | Загружает `MapiCalendar` из указанного потока асинхронно. |
| static [LoadAsync](../../aspose.email.mapi/mapicalendar/loadasync/#loadasync_1)(string, CancellationToken) | Загружает `MapiCalendar` из указанного файла асинхронно. |

## Замечания

Этот класс служит оболочкой для [`MapiMessage`](../mapimessage/), упрощая процесс обработки информации о календаре из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным календаря и их изменения внутри сообщения MAPI.

## Примеры

В следующем примере показано, как получить объект `MapiCalendar` из [`MapiMessage`](../mapimessage/).

[C#]

```csharp
var msg = MapiMessage.Load("calendar.msg");

// Проверьте, является ли загруженное сообщение поддерживаемым типом календаря
if (msg.SupportedType == MapiItemType.Calendar)
{
    // Преобразуйте сообщение MAPI в объект MapiCalendar
    var mapiCalendar = (MapiCalendar)msg.ToMapiMessageItem();
    
    // Отобразите некоторую информацию о календаре
    Console.WriteLine(mapiCalendar.Subject);
    Console.WriteLine(mapiCalendar.StartDate);
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("calendar.msg")

' Check if the loaded message is a supported calendar type
If msg.SupportedType = MapiItemType.Calendar Then
    ' Convert the MAPI message to a MapiCalendar object
    Dim mapiCalendar = DirectCast(msg.ToMapiMessageItem(), MapiCalendar)
    
    ' Display some calendar info
    Console.WriteLine(mapiCalendar.Subject)
    Console.WriteLine(mapiCalendar.StartDate)
End If
```

### См. также

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


