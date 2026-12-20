---
title: "Класс Appointment"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.Appointment. Представляет календарное событие, такое как встреча или назначение, которое можно прочитать из iCalendar ICS или Outlook MSG и сохранить, либо отправить по электронной почте как запрос на встречу."
type: docs
weight: 410
url: /ru/net/aspose.email.calendar/appointment/
---
## Appointment class

Представляет событие календаря, например встречу или назначение, которое можно прочитать и сохранить в iCalendar (ICS) или Outlook MSG, либо отправить по электронной почте как запрос на встречу.

```csharp
public class Appointment
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Appointment](appointment/#constructor)(string, DateTime, DateTime, MailAddress, MailAddressCollection) | Инициализирует новый экземпляр класса `Appointment` с местоположением, временем, организатором и участниками события. |
| [Appointment](appointment/#constructor_1)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection) | Инициализирует новый экземпляр класса `Appointment` с местоположением, кратким описанием, описанием, временем, организатором и участниками события. |
| [Appointment](appointment/#constructor_2)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, RecurrencePattern) | Инициализирует новый экземпляр класса `Appointment` для повторяющегося события. |
| [Appointment](appointment/#constructor_3)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, string) | Инициализирует новый экземпляр класса `Appointment` с явно указанным уникальным идентификатором. |
| [Appointment](appointment/#constructor_4)(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, string, RecurrencePattern) | Инициализирует новый экземпляр класса `Appointment` для повторяющегося события с явно указанным уникальным идентификатором. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachments](../../aspose.email.calendar/appointment/attachments/) { get; } | Получает файлы, прикреплённые к событию. |
| [Attendees](../../aspose.email.calendar/appointment/attendees/) { get; set; } | Получает или задаёт участников события, за исключением необязательных, которые находятся в `OptionalAttendees`. |
| [Class](../../aspose.email.calendar/appointment/class/) { get; set; } | Получает или задаёт классификацию доступа события (свойство iCalendar CLASS). |
| [CreatedDate](../../aspose.email.calendar/appointment/createddate/) { get; set; } | Получает или задаёт дату и время создания события (свойство iCalendar CREATED). |
| [DateTimeStamp](../../aspose.email.calendar/appointment/datetimestamp/) { get; set; } | Получает или задаёт дату и время создания объекта iCalendar (свойство iCalendar DTSTAMP). |
| [Description](../../aspose.email.calendar/appointment/description/) { get; set; } | Получает или задаёт текстовое описание события. |
| [EndDate](../../aspose.email.calendar/appointment/enddate/) { get; set; } | Получает или задаёт дату и время окончания события. |
| [EndTimeZone](../../aspose.email.calendar/appointment/endtimezone/) { get; set; } | Получает или задаёт часовой пояс окончания события. |
| [Flags](../../aspose.email.calendar/appointment/flags/) { get; set; } | Получает или задаёт флаги события, например, длится ли оно весь день. |
| [HtmlDescription](../../aspose.email.calendar/appointment/htmldescription/) { get; set; } | Получает или задаёт HTML‑версию описания. |
| [LastModifiedDate](../../aspose.email.calendar/appointment/lastmodifieddate/) { get; set; } | Получает или задаёт дату и время последнего изменения события (свойство iCalendar LAST-MODIFIED). |
| [Location](../../aspose.email.calendar/appointment/location/) { get; set; } | Получает или задаёт местоположение события. |
| [MethodType](../../aspose.email.calendar/appointment/methodtype/) { get; set; } | Получает или задаёт iCalendar METHOD события, например, запрос или отмену. Значение по умолчанию для новой встречи — `AppointmentMethodType.Request`. |
| [MicrosoftBusyStatus](../../aspose.email.calendar/appointment/microsoftbusystatus/) { get; set; } | Получает или задаёт, как время события отображается в календаре организатора, например, занято или свободно (свойство X-MICROSOFT-CDO-BUSYSTATUS). |
| [MicrosoftImportance](../../aspose.email.calendar/appointment/microsoftimportance/) { get; set; } | Получает или задаёт важность события (свойство X-MICROSOFT-CDO-IMPORTANCE). |
| [MicrosoftIntendedStatus](../../aspose.email.calendar/appointment/microsoftintendedstatus/) { get; set; } | Получает или задает, как организатор хочет, чтобы участники отображали время встречи, например занято или свободно (свойство X-MICROSOFT-CDO-INTENDEDSTATUS). |
| [MSProperties](../../aspose.email.calendar/appointment/msproperties/) { get; } | Получает свойства события, специфичные для Microsoft (те, названия которых начинаются с X-MICROSOFT), в виде словаря, где ключом является имя свойства. |
| [OptionalAttendees](../../aspose.email.calendar/appointment/optionalattendees/) { get; } | Получает необязательных участников события (те, у кого ROLE=OPT-PARTICIPANT). |
| [Organizer](../../aspose.email.calendar/appointment/organizer/) { get; set; } | Получает или задает организатора события. |
| [ProductId](../../aspose.email.calendar/appointment/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего событие (свойство iCalendar PRODID). |
| [Recurrence](../../aspose.email.calendar/appointment/recurrence/) { get; set; } | Получает или задает шаблон повторения события, или `null`, если оно не повторяется. |
| [Reminders](../../aspose.email.calendar/appointment/reminders/) { get; } | Получает напоминания (будильники) события. |
| [SequenceId](../../aspose.email.calendar/appointment/sequenceid/) { get; } | Получает номер последовательности ревизии события (свойство iCalendar SEQUENCE), как прочитано из источника. |
| [StartDate](../../aspose.email.calendar/appointment/startdate/) { get; set; } | Получает или задает дату и время начала события. |
| [StartTimeZone](../../aspose.email.calendar/appointment/starttimezone/) { get; set; } | Получает или задает часовой пояс начала события. |
| [Status](../../aspose.email.calendar/appointment/status/) { get; set; } | Получает или задает статус события, например предварительный или подтверждённый (свойство iCalendar STATUS). Значение по умолчанию для новой встречи — `AppointmentStatus.Tentative`. |
| [Summary](../../aspose.email.calendar/appointment/summary/) { get; set; } | Получает или задает краткое описание (тему) события. |
| [Transparency](../../aspose.email.calendar/appointment/transparency/) { get; set; } | Получает или задает, блокирует ли событие время в поиске свободного/занятого (свойство iCalendar TRANSP). Значение по умолчанию для новой встречи — `AppointmentTransparency.Opaque`. |
| [UniqueId](../../aspose.email.calendar/appointment/uniqueid/) { get; set; } | Получает или задает уникальный идентификатор события (свойство iCalendar UID). В Microsoft Exchange он соответствует свойству MAPI PidLidGlobalObjectId. |
| [Version](../../aspose.email.calendar/appointment/version/) { get; } | Получает версию календаря, из которого было прочитано событие: 2.0 для iCalendar (ICS), 1.0 для vCalendar (VCS). |

## Методы

| Имя | Описание |
| --- | --- |
| static [Load](../../aspose.email.calendar/appointment/load/#load)(Stream) | Загружает встречу из потока данных iCalendar (ICS). |
| static [Load](../../aspose.email.calendar/appointment/load/#load_3)(string) | Загружает встречу из файла iCalendar (ICS). |
| static [Load](../../aspose.email.calendar/appointment/load/#load_1)(Stream, AppointmentLoadOptions) | Загружает встречу из потока данных iCalendar (ICS) с указанными параметрами. |
| static [Load](../../aspose.email.calendar/appointment/load/#load_2)(Stream, bool) | Загружает встречу из потока данных iCalendar (ICS), при необходимости преобразуя её время в локальный часовой пояс. |
| static [Load](../../aspose.email.calendar/appointment/load/#load_4)(string, AppointmentLoadOptions) | Загружает встречу из файла iCalendar (ICS) с указанными параметрами. |
| [CancelAppointment](../../aspose.email.calendar/appointment/cancelappointment/#cancelappointment)() | Создаёт отмену этой встречи (iCalendar METHOD:CANCEL) для отправки её участникам. |
| [CancelAppointment](../../aspose.email.calendar/appointment/cancelappointment/#cancelappointment_1)(int) | Создаёт отмену этой встречи (iCalendar METHOD:CANCEL) с указанным номером последовательности. |
| [GetAppointmentHtml](../../aspose.email.calendar/appointment/getappointmenthtml/)() | Возвращает детали встречи в виде HTML. |
| [GetAppointmentText](../../aspose.email.calendar/appointment/getappointmenttext/#getappointmenttext)() | Возвращает детали встречи в виде простого текста. |
| [GetAppointmentText](../../aspose.email.calendar/appointment/getappointmenttext/#getappointmenttext_1)(AppointmentFormattingOptions) | Возвращает детали встречи, отформатированные с использованием указанных шаблонов. |
| [RequestApointment](../../aspose.email.calendar/appointment/requestapointment/#requestapointment)() | Создает запрос на встречу для этой встречи, с METHOD, установленным в `MethodType` и номером последовательности 0. |
| [RequestApointment](../../aspose.email.calendar/appointment/requestapointment/#requestapointment_1)(AppointmentMethodType) | Создает запрос на встречу для этой встречи с указанным iCalendar METHOD. |
| [RequestApointment](../../aspose.email.calendar/appointment/requestapointment/#requestapointment_2)(int) | Создает запрос на встречу для этой встречи с указанным номером последовательности. |
| [ResetTimeZone](../../aspose.email.calendar/appointment/resettimezone/)() | Устанавливает часовые пояса начала и окончания события в локальный часовой пояс компьютера. |
| [Save](../../aspose.email.calendar/appointment/save/#save)(Stream) | Сохраняет встречу в поток в формате iCalendar (ICS). |
| [Save](../../aspose.email.calendar/appointment/save/#save_3)(string) | Сохраняет встречу в файл iCalendar (ICS). |
| [Save](../../aspose.email.calendar/appointment/save/#save_1)(Stream, AppointmentSaveFormat) | Сохраняет встречу в поток в указанном формате с параметрами по умолчанию. |
| [Save](../../aspose.email.calendar/appointment/save/#save_2)(Stream, AppointmentSaveOptions) | Сохраняет встречу в поток с указанными параметрами. |
| [Save](../../aspose.email.calendar/appointment/save/#save_4)(string, AppointmentSaveFormat) | Сохраняет встречу в файл в указанном формате с параметрами по умолчанию. |
| [Save](../../aspose.email.calendar/appointment/save/#save_5)(string, AppointmentSaveOptions) | Сохраняет встречу в файл с указанными параметрами. |
| [SetTimeZone](../../aspose.email.calendar/appointment/settimezone/)(string) | Устанавливает как часовой пояс начала, так и часовой пояс окончания события. |
| [ToMailMessage](../../aspose.email.calendar/appointment/tomailmessage/#tomailmessage)() | Создает электронное сообщение, которое содержит эту встречу как запрос на встречу. |
| [ToMailMessage](../../aspose.email.calendar/appointment/tomailmessage/#tomailmessage_1)(AppointmentAction) | Создает электронное сообщение, которое содержит эту встречу как запрос на встречу, обновление или отмену. |
| [ToMailMessage](../../aspose.email.calendar/appointment/tomailmessage/#tomailmessage_2)(AppointmentAction, int) | Создает электронное сообщение, которое содержит эту встречу как запрос на встречу, обновление или отмену. |
| [ToMapiMessage](../../aspose.email.calendar/appointment/tomapimessage/)() | Преобразует встречу в сообщение Outlook, которое затем можно сохранить как файл .msg. |
| [UpdateAppointment](../../aspose.email.calendar/appointment/updateappointment/#updateappointment)() | Создает обновление этой встречи для отправки её участникам. |
| [UpdateAppointment](../../aspose.email.calendar/appointment/updateappointment/#updateappointment_1)(int) | Создает обновление этой встречи с указанным номером последовательности. |

## Замечания

Используйте [`Load`](./load/) для чтения события из файла .ics или потока и [`Save`](./save/) для записи его. Чтобы отправить запрос на встречу, добавьте представление, возвращаемое [`RequestApointment`](./requestapointment/), в [`MailMessage`](../../aspose.email/mailmessage/), или вызовите [`ToMailMessage`](./tomailmessage/).

Жизненный цикл встречи охватывается тремя методами: [`RequestApointment`](./requestapointment/) приглашает участников, [`UpdateAppointment`](./updateappointment/) информирует их об изменении и [`CancelAppointment`](./cancelappointment/) отменяет встречу. Каждый из них повышает номер последовательности, чтобы получатели могли различать версии.

Календарь может содержать более одного события. [`Load`](./load/) возвращает только первое, поэтому используйте [`CalendarReader`](../calendarreader/) для чтения всех и [`CalendarWriter`](../calendarwriter/) для записи нескольких событий в один файл.

Установите [`Recurrence`](./recurrence/), чтобы превратить событие в повторяющуюся серию, и добавьте объекты [`AppointmentReminder`](../appointmentreminder/) в [`Reminders`](./reminders/), чтобы приложение календаря предупреждало пользователя до начала.

## Примеры

Этот пример демонстрирует, как добавить календарь в сообщение E-Mail.

[C#]

```csharp
MailMessage msg = new MailMessage();

//участники события
MailAddressCollection attendees = new MailAddressCollection();
attendees.Add(new MailAddress("person1@domain.com"));
attendees.Add(new MailAddress("person2@domain.com"));
attendees.Add(new MailAddress("person3@domain.com"));

//создать встречу
Appointment app = new Appointment("Room 112",new DateTime(2006,7,17,13,0,0),new DateTime(2006,7,17,14,0,0),new MailAddress("somebody@domain.com"), attendees );
app.Summary = "Release Meeting";
app.Description = "Discuss for the next release";

//добавить календарь в сообщение
msg.AddAlternateView(app.RequestApointment());

//отправить электронное сообщение
SmtpClient smtp= new SmtpClient("smtp.server.com", 25, "user", "password");
smtp.Send(msg);
```

[Visual Basic]

```csharp
Dim msg As MailMessage =  New MailMessage() 

'attendees for the event
Dim attendees As MailAddressCollection =  New MailAddressCollection() 
attendees.Add(New MailAddress("person1@domain.com"))
attendees.Add(New MailAddress("person2@domain.com"))
attendees.Add(New MailAddress("person3@domain.com"))

'create appointment
Dim app As Appointment =  New Appointment("Room 112",New DateTime(2006,7,17,13,0,0),New DateTime(2006,7,17,14,0,0),New MailAddress("somebody@domain.com"),attendees) 
app.Summary = "Release Meeting"
app.Description = "Discuss for the next release"

'add calendar to the message
msg.AddAlternateView(app.RequestApointment())
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


