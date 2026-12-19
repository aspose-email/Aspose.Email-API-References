---
title: "класс Aspose::Email::Calendar::Appointment"
linktitle: "Appointment"
articleTitle: "Appointment"
second_title: "Aspose.Email for C++"
description: "Представляет календарь для электронного письма."
type: docs
weight: 10
url: /ru/cpp/aspose.email.calendar/appointment/
---

## Appointment class

Представляет календарь для электронного письма.

В этом примере показано, как добавить календарь к электронному письму.

```csharp
MailMessage msg = new MailMessage();
 
//участники события
MailAddressCollection attendees = new MailAddressCollection();
attendees.Add(new MailAddress("person1@domain.com"));
attendees.Add(new MailAddress("person2@domain.com"));
attendees.Add(new MailAddress("person3@domain.com"));
 
//создать встречу
Appointment app = new Appointment("Room 112",new DateTime(2006,7,17,13,0,0),new DateTime(2006,7,17,14,0,0),new MailAddress("somebody@domain.com"), attendees );
cal.Summary = "Release Meetting";
cal.Description = "Discuss for the next release";
 
//добавить календарь в сообщение
msg.AddAlternateView(app.RequestApointment());
 
//отправить электронное письмо
SmtpClient smtp= new SmtpClient("smtp.server.com", 25, "user", "password");
smtp.Send(msg);
```

```vb
Dim msg As MailMessage =  New MailMessage()
 
'attendees for the event
Dim attendees As MailAddressCollection =  New MailAddressCollection()
attendees.Add(New MailAddress("person1@domain.com"))
attendees.Add(New MailAddress("person2@domain.com"))
attendees.Add(New MailAddress("person3@domain.com"))
 
'create calendar
Dim cal As Appointment =  New Appointment("Room 112",New DateTime(2006,7,17,13,0,0),New DateTime(2006,7,17,14,0,0),New MailAddress("somebody@domain.com"),attendees)
cal.Summary = "Release Meetting"
cal.Description = "Discuss for the next release"
 
'add calendar to the message
msg.AddAlternateView(app.RequestApointment())
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Appointment (8 overloads)](./appointment/) | Создать новый экземпляр класса Appointment. |

## Методы

| Имя | Описание |
| --- | --- |
| [CancelAppointment (2 overloads)](./cancelappointment/) | Отменяет встречу. |
| [get_Action](./get_action/) | Получает действие встречи. |
| [get_Attachments](./get_attachments/) | Получает коллекцию вложений встречи. |
| [get_Attendees](./get_attendees/) | Получает участников. |
| [get_Class](./get_class/) | Указывает классификацию доступа для встречи. |
| [get_CreatedDate](./get_createddate/) | Получает дату и время создания календарной информации. |
| [get_DateTimeStamp](./get_datetimestamp/) | Получает дату/время, когда был создан экземпляр объекта iCalendar. |
| [get_Description](./get_description/) | Получает описание. |
| [get_EndDate](./get_enddate/) | Получает дату окончания. |
| [get_EndTimeZone](./get_endtimezone/) | Временная зона окончания |
| [get_EndTimeZoneInfo](./get_endtimezoneinfo/) | Временная зона окончания |
| [get_ExtendedProperties](./get_extendedproperties/) | Получает расширенные свойства элемента. |
| [get_Flags](./get_flags/) | Получает флаги встречи |
| [get_HtmlDescription](./get_htmldescription/) | Получает HTML‑представление описания. |
| [get_Id](./get_id/) | Идентификатор объекта |
| [get_IsDescriptionHtml](./get_isdescriptionhtml/) | Получает значение, указывающее, находится ли описание в формате HTML |
| [get_LastModifiedDate](./get_lastmodifieddate/) | Получает дату и время последнего изменения информации календаря. |
| [get_Location](./get_location/) | Получает местоположение. |
| [get_MethodType](./get_methodtype/) | Получает тип метода объекта iCalendar, связанный с объектом календаря. |
| [get_MicrosoftBusyStatus](./get_microsoftbusystatus/) | Указывает статус BUSY встречи. |
| [get_MicrosoftImportance](./get_microsoftimportance/) | Указывает важность встречи. |
| [get_MicrosoftIntendedStatus](./get_microsoftintendedstatus/) | Указывает статус INTENDED встречи. |
| [get_OptionalAttendees](./get_optionalattendees/) | Получает необязательных участников. |
| [get_Organizer](./get_organizer/) | Получает организатора. |
| [get_Recurrence](./get_recurrence/) | Получает шаблон повторения. |
| [get_Reminders](./get_reminders/) | Содержит коллекцию объектов AppointmentReminder. |
| [get_SequenceId](./get_sequenceid/) | Получает идентификатор последовательности. |
| [get_StartDate](./get_startdate/) | Получает дату начала. |
| [get_StartTimeZone](./get_starttimezone/) | Часовой пояс начала |
| [get_StartTimeZoneInfo](./get_starttimezoneinfo/) | Часовой пояс начала |
| [get_Status](./get_status/) | Получает общий статус или подтверждение объекта. |
| [get_Summary](./get_summary/) | Получает сводку. |
| [get_Transparency](./get_transparency/) | Указывает, должна ли эта встреча быть видна в поиске доступности. |
| [get_UniqueId](./get_uniqueid/) | Получает строковое значение, содержащее GUID элемента календаря. В MS Exchange это свойство mapi PidLidGlobalObjectId. |
| [get_Version](./get_version/) | Получает версию файла ICS/VCS. |
| [GetAppointmentHtml](./getappointmenthtml/) | Получает HTML календаря. |
| [GetAppointmentText (2 overloads)](./getappointmenttext/) | Получает текст календаря. |
| [GetMediaTypeValue](./getmediatypevalue/) |  |
| [Load (5 overloads)](./load/) | Загружает встречу из потока |
| [RequestApointment (3 overloads)](./requestapointment/) | Запрашивает встречу. |
| [ResetTimeZone](./resettimezone/) | Установить локальный часовой пояс |
| [Save (6 overloads)](./save/) | Сохраняет встречу в файл в формате iCalendar, используя параметры сохранения по умолчанию. |
| [set_Action](./set_action/) | Устанавливает действие встречи |
| [set_Attendees](./set_attendees/) | Устанавливает участников. |
| [set_Class](./set_class/) | Указывает классификацию доступа для встречи. |
| [set_CreatedDate](./set_createddate/) | Устанавливает дату и время создания информации календаря. |
| [set_DateTimeStamp](./set_datetimestamp/) | Устанавливает дату/время создания экземпляра объекта iCalendar. |
| [set_Description](./set_description/) | Устанавливает описание. |
| [set_EndDate](./set_enddate/) | Устанавливает дату окончания. |
| [set_EndTimeZone](./set_endtimezone/) | Временная зона окончания |
| [set_EndTimeZoneInfo](./set_endtimezoneinfo/) | Временная зона окончания |
| [set_Flags](./set_flags/) | Устанавливает флаги встречи. |
| [set_HtmlDescription](./set_htmldescription/) | Устанавливает HTML-представление описания. |
| [set_IsDescriptionHtml](./set_isdescriptionhtml/) | Устанавливает значение, указывающее, находится ли описание в формате HTML |
| [set_LastModifiedDate](./set_lastmodifieddate/) | Устанавливает дату и время последнего изменения информации календаря. |
| [set_Location](./set_location/) | Устанавливает местоположение. |
| [set_MethodType](./set_methodtype/) | Устанавливает тип метода объекта iCalendar, связанный с объектом календаря. |
| [set_MicrosoftBusyStatus](./set_microsoftbusystatus/) | Указывает статус BUSY встречи. |
| [set_MicrosoftImportance](./set_microsoftimportance/) | Указывает важность встречи. |
| [set_MicrosoftIntendedStatus](./set_microsoftintendedstatus/) | Указывает статус INTENDED встречи. |
| [set_Organizer](./set_organizer/) | Устанавливает организатора. |
| [set_Recurrence](./set_recurrence/) | Устанавливает шаблон повторения. |
| [set_SequenceId](./set_sequenceid/) | Получает идентификатор последовательности. |
| [set_StartDate](./set_startdate/) | Устанавливает дату начала. |
| [set_StartTimeZone](./set_starttimezone/) | Часовой пояс начала |
| [set_StartTimeZoneInfo](./set_starttimezoneinfo/) | Часовой пояс начала |
| [set_Status](./set_status/) | Устанавливает общий статус или подтверждение для объекта. |
| [set_Summary](./set_summary/) | Устанавливает краткое содержание. |
| [set_Transparency](./set_transparency/) | Указывает, должна ли эта встреча быть видна в поиске доступности. |
| [set_UniqueId](./set_uniqueid/) | Устанавливает строковое значение, содержащее GUID элемента календаря. В MS Exchange это свойство mapi PidLidGlobalObjectId. |
| [set_Version](./set_version/) | Получает версию файла ICS/VCS. |
| [SetTimeZone](./settimezone/) | Установить часовой пояс |
| [ToMailMessage (3 overloads)](./tomailmessage/) | Преобразует элемент ICalendar (.ics) в сообщение MIME (.eml). |
| [ToMapiMessage](./tomapimessage/) | Преобразует элемент ICalendar (.ics) в сообщение MAPI (.msg). |
| [UpdateAppointment (2 overloads)](./updateappointment/) | Обновляет встречу. |
| [Aspose::Email::Clients::Google::Commands::CalendarAPI::V3::Parsers::AppointmentReader](./asposeemailclientsgooglecommandscalendarapiv3parsersappointmentreader/) |  |
| [Aspose::Email::Clients::Google::Commands::CalendarAPI::V3::Parsers::AppointmentWriter](./asposeemailclientsgooglecommandscalendarapiv3parsersappointmentwriter/) |  |
| [Aspose::Email::Storage::Zimbra::ZimbraCalendar](./asposeemailstoragezimbrazimbracalendar/) |  |
| [Aspose::Email::Tools::CalendarConverter](./asposeemailtoolscalendarconverter/) |  |
| [CalendarWriter](./calendarwriter/) |  |
| [categories](./categories/) |  |
| [exDates](./exdates/) |  |
| [extendedProperties](./extendedproperties/) |  |
| [isLoaded](./isloaded/) |  |
| [optionalAttendees](./optionalattendees/) |  |
| [recurrenceSpecialCases](./recurrencespecialcases/) |  |
| [sequence](./sequence/) |  |
| [sequenceId](./sequenceid/) |  |

