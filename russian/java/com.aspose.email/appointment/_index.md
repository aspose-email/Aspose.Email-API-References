---
title: "Appointment"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет календарь в электронном письме."
type: docs
weight: 33
url: /ru/java/com.aspose.email/appointment/
---

**Inheritance:**
java.lang.Object
```
public class Appointment
```

Представляет календарь в электронном письме.

--------------------

> This example demonstrates how to add a calendar to an E-Mail message.
> 
> [Java]
> 
> ```
> MailMessage msg = new MailMessage();
> 
>      //attendees for the event
>      MailAddressCollection attendees = new MailAddressCollection();
>      attendees.add(new MailAddress("person1@domain.com"));
>      attendees.add(new MailAddress("person2@domain.com"));
>      attendees.add(new MailAddress("person3@domain.com"));
> 
>      //create appointment
>      Appointment app = new Appointment("Room 112",
>           new Date(2006,7,17,13,0,0), new Date(2006,7,17,14,0,0),
>           new MailAddress("somebody@domain.com"),
>           attendees );
>      app.setSummary("Release Meetting");
>      app.setDescription("Discuss for the next release");
> 
>      //add calendar to the message
>      msg.addAlternateView(app.requestApointment());
> ```
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Appointment(String location, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)](#Appointment-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-) | Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment). |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-) | Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment). |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-) | Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment). |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, RecurrencePattern recurrencePattern)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-com.aspose.email.RecurrencePattern-) | Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment). |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid, RecurrencePattern recurrencePattern)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-com.aspose.email.RecurrencePattern-) | Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment). |
## Методы

| Метод | Описание |
| --- | --- |
| [cancelAppointment()](#cancelAppointment--) | Отменяет встречу. |
| [cancelAppointment(int seqId)](#cancelAppointment-int-) | Отменяет встречу. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAppointmentClass()](#getAppointmentClass--) | Указывает классификацию доступа для встречи. |
| [getAppointmentHtml()](#getAppointmentHtml--) | Получает HTML календаря. |
| [getAppointmentText()](#getAppointmentText--) | Получает текст календаря. |
| [getAppointmentText(AppointmentFormattingOptions formattingOptions)](#getAppointmentText-com.aspose.email.AppointmentFormattingOptions-) | Получает текст календаря. |
| [getAttachments()](#getAttachments--) | Получает коллекцию вложений встречи. |
| [getAttendees()](#getAttendees--) | Получает или задает участников. |
| [getClass()](#getClass--) |  |
| [getCreatedDate()](#getCreatedDate--) | Получает или задает дату и время создания информации календаря. |
| [getDateTimeStamp()](#getDateTimeStamp--) | Получает или задает дату/время создания экземпляра объекта iCalendar. |
| [getDescription()](#getDescription--) | Получает или задает описание. |
| [getEndDate()](#getEndDate--) | Получает или задает конечную дату. |
| [getEndTimeZone()](#getEndTimeZone--) | Конечный часовой пояс |
| [getFlags()](#getFlags--) | Получает или задает флаги встречи. |
| [getHtmlDescription()](#getHtmlDescription--) | Получает или задает HTML-представление описания. |
| [getLastModifiedDate()](#getLastModifiedDate--) | Получает или задает дату и время последнего изменения информации календаря. |
| [getLocation()](#getLocation--) | Получает или задает местоположение. |
| [getMethodType()](#getMethodType--) | Получает или задает тип метода объекта iCalendar, связанный с объектом календаря. |
| [getMicrosoftBusyStatus()](#getMicrosoftBusyStatus--) | Указывает статус BUSY встречи. |
| [getMicrosoftImportance()](#getMicrosoftImportance--) | Указывает важность встречи. |
| [getMicrosoftIntendedStatus()](#getMicrosoftIntendedStatus--) | Указывает статус INTENDED встречи. |
| [getOptionalAttendees()](#getOptionalAttendees--) | Получает необязательных участников. |
| [getOrganizer()](#getOrganizer--) | Получает или задает организатора. |
| [getRecurrence()](#getRecurrence--) | Получает или задает шаблон повторения. |
| [getReminders()](#getReminders--) | Содержит коллекцию объектов AppointmentReminder [AppointmentReminder](../../com.aspose.email/appointmentreminder). |
| [getSequenceId()](#getSequenceId--) | Получает идентификатор последовательности. |
| [getStartDate()](#getStartDate--) | Получает или задает дату начала. |
| [getStartTimeZone()](#getStartTimeZone--) | Часовой пояс начала |
| [getStatus()](#getStatus--) | Получает или задает общий статус или подтверждение для объекта. |
| [getSummary()](#getSummary--) | Получает или задает сводку. |
| [getTransparency()](#getTransparency--) | Указывает, будет ли это назначение видно в поиске доступности. |
| [getUniqueId()](#getUniqueId--) | Получает или задает строковое значение, содержащее GUID элемента календаря. |
| [getVersion()](#getVersion--) | Получает версию файла ICS/VCS. |
| [hashCode()](#hashCode--) |  |
| [isDescriptionHtml()](#isDescriptionHtml--) | Получает или задает значение, указывающее, находится ли описание в формате HTML. |
| [load(InputStream stream)](#load-java.io.InputStream-) | Загружает [Appointment](../../com.aspose.email/appointment) из потока |
| [load(InputStream stream, boolean applyLocalTimeZone)](#load-java.io.InputStream-boolean-) | Загружает [Appointment](../../com.aspose.email/appointment) из потока |
| [load(InputStream stream, AppointmentLoadOptions options)](#load-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-) | Загружает [Appointment](../../com.aspose.email/appointment) из потока |
| [load(String filePath)](#load-java.lang.String-) | Загружает [Appointment](../../com.aspose.email/appointment) из файла. |
| [load(String filePath, AppointmentLoadOptions options)](#load-java.lang.String-com.aspose.email.AppointmentLoadOptions-) | Загружает [Appointment](../../com.aspose.email/appointment) из файла. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [requestApointment()](#requestApointment--) | Запрашивает встречу. |
| [requestApointment(int seqId)](#requestApointment-int-) | Запрашивает встречу. |
| [requestApointmentByMethodType(int methodType)](#requestApointmentByMethodType-int-) | Запрашивает встречу. |
| [resetTimeZone()](#resetTimeZone--) | Установить локальный часовой пояс |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Сохраняет встречу в файл в формате iCalendar, используя параметры сохранения по умолчанию |
| [save(OutputStream stream, AppointmentSaveOptions saveOptions)](#save-java.io.OutputStream-com.aspose.email.AppointmentSaveOptions-) | Сохраняет встречу в поток с указанными параметрами сохранения |
| [save(OutputStream stream, int saveFormat)](#save-java.io.OutputStream-int-) | Сохраняет встречу в поток в указанном формате, используя параметры сохранения по умолчанию |
| [save(String filePath)](#save-java.lang.String-) | Сохраняет встречу в файл в формате iCalendar, используя параметры сохранения по умолчанию |
| [save(String filePath, AppointmentSaveOptions saveOptions)](#save-java.lang.String-com.aspose.email.AppointmentSaveOptions-) | Сохраняет встречу в файл с указанными параметрами сохранения |
| [save(String filePath, int saveFormat)](#save-java.lang.String-int-) | Сохраняет встречу в файл в указанном формате, используя параметры сохранения по умолчанию |
| [setAppointmentClass(int value)](#setAppointmentClass-int-) | Указывает классификацию доступа для встречи. |
| [setAttendees(MailAddressCollection value)](#setAttendees-com.aspose.email.MailAddressCollection-) | Получает или задает участников. |
| [setCreatedDate(Date value)](#setCreatedDate-java.util.Date-) | Получает или задает дату и время создания информации календаря. |
| [setDateTimeStamp(Date value)](#setDateTimeStamp-java.util.Date-) | Получает или задает дату/время создания экземпляра объекта iCalendar. |
| [setDescription(String value)](#setDescription-java.lang.String-) | Получает или задает описание. |
| [setDescriptionHtml(boolean value)](#setDescriptionHtml-boolean-) | Получает или задает значение, указывающее, находится ли описание в формате HTML. |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | Получает или задает конечную дату. |
| [setEndTimeZone(String value)](#setEndTimeZone-java.lang.String-) | Конечный часовой пояс |
| [setFlags(int value)](#setFlags-int-) | Получает или задает флаги встречи. |
| [setHtmlDescription(String value)](#setHtmlDescription-java.lang.String-) | Получает или задает HTML-представление описания. |
| [setLastModifiedDate(Date value)](#setLastModifiedDate-java.util.Date-) | Получает или задает дату и время последнего изменения информации календаря. |
| [setLocation(String value)](#setLocation-java.lang.String-) | Получает или задает местоположение. |
| [setMethodType(int value)](#setMethodType-int-) | Получает или задает тип метода объекта iCalendar, связанный с объектом календаря. |
| [setMicrosoftBusyStatus(int value)](#setMicrosoftBusyStatus-int-) | Указывает статус BUSY встречи. |
| [setMicrosoftImportance(int value)](#setMicrosoftImportance-int-) | Указывает важность встречи. |
| [setMicrosoftIntendedStatus(int value)](#setMicrosoftIntendedStatus-int-) | Указывает статус INTENDED встречи. |
| [setOrganizer(MailAddress value)](#setOrganizer-com.aspose.email.MailAddress-) | Получает или задает организатора. |
| [setRecurrence(RecurrencePattern value)](#setRecurrence-com.aspose.email.RecurrencePattern-) | Получает или задает шаблон повторения. |
| [setStartDate(Date value)](#setStartDate-java.util.Date-) | Получает или задает дату начала. |
| [setStartTimeZone(String value)](#setStartTimeZone-java.lang.String-) | Часовой пояс начала |
| [setStatus(int value)](#setStatus-int-) | Получает или задает общий статус или подтверждение для объекта. |
| [setSummary(String value)](#setSummary-java.lang.String-) | Получает или задает сводку. |
| [setTimeZone(String tzName)](#setTimeZone-java.lang.String-) | Установить часовой пояс |
| [setTransparency(int value)](#setTransparency-int-) | Указывает, будет ли это назначение видно в поиске доступности. |
| [setUniqueId(String value)](#setUniqueId-java.lang.String-) | Получает или задает строковое значение, содержащее GUID элемента календаря. |
| [toMailMessage()](#toMailMessage--) | Преобразует элемент ICalendar (.ics) в сообщение MIME (.eml). |
| [toMailMessage(int action)](#toMailMessage-int-) | Преобразует элемент ICalendar (.ics) в сообщение MIME (.eml). |
| [toMailMessage(int action, int seqId)](#toMailMessage-int-int-) | Преобразует элемент ICalendar (.ics) в сообщение MIME (.eml). |
| [toMapiMessage()](#toMapiMessage--) | Преобразует элемент ICalendar (.ics) в сообщение MAPI (.msg). |
| [toString()](#toString--) |  |
| [updateAppointment()](#updateAppointment--) | Обновляет встречу. |
| [updateAppointment(int seqId)](#updateAppointment-int-) | Обновляет встречу. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Appointment(String location, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees) {#Appointment-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-}
```
public Appointment(String location, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)
```


Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| location | java.lang.String | Местоположение события календаря. |
| startDate | java.util.Date | Время начала события календаря. |
| endDate | java.util.Date | Время окончания события календаря. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | Организатор события календаря. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Участники события календаря. |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)
```


Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| location | java.lang.String | Местоположение события календаря. |
| summary | java.lang.String | Сводка календарного события. |
| описание | java.lang.String | Описание календарного события. |
| startDate | java.util.Date | Время начала события календаря. |
| endDate | java.util.Date | Время окончания события календаря. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | Организатор события календаря. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Участники события календаря. |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid)
```


Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| location | java.lang.String | Местоположение события календаря. |
| summary | java.lang.String | Сводка календарного события. |
| описание | java.lang.String | Описание календарного события. |
| startDate | java.util.Date | Время начала события календаря. |
| endDate | java.util.Date | Время окончания события календаря. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | Организатор события календаря. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Участники события календаря. |
| uid | java.lang.String | Уникальный идентификатор календарного события. |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, RecurrencePattern recurrencePattern) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-com.aspose.email.RecurrencePattern-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, RecurrencePattern recurrencePattern)
```


Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| location | java.lang.String | Местоположение события календаря. |
| summary | java.lang.String | Сводка календарного события. |
| описание | java.lang.String | Описание календарного события. |
| startDate | java.util.Date | Время начала события календаря. |
| endDate | java.util.Date | Время окончания события календаря. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | Организатор события календаря. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Участники события календаря. |
| recurrencePattern | [RecurrencePattern](../../com.aspose.email/recurrencepattern) | Шаблон повторения. |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid, RecurrencePattern recurrencePattern) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-com.aspose.email.RecurrencePattern-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid, RecurrencePattern recurrencePattern)
```


Инициализировать новый экземпляр класса [Appointment](../../com.aspose.email/appointment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| location | java.lang.String | Местоположение события календаря. |
| summary | java.lang.String | Сводка календарного события. |
| описание | java.lang.String | Описание календарного события. |
| startDate | java.util.Date | Время начала события календаря. |
| endDate | java.util.Date | Время окончания события календаря. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | Организатор события календаря. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | Участники события календаря. |
| uid | java.lang.String | Уникальный идентификатор календарного события. |
| recurrencePattern | [RecurrencePattern](../../com.aspose.email/recurrencepattern) | Шаблон повторения. |

### cancelAppointment() {#cancelAppointment--}
```
public final AlternateView cancelAppointment()
```


Отменяет встречу.

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - AlternateView[AlternateView](../../com.aspose.email/alternateview) that represents the format to view an email message.
### cancelAppointment(int seqId) {#cancelAppointment-int-}
```
public final AlternateView cancelAppointment(int seqId)
```


Отменяет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| seqId | int | Идентификатор последовательности. |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - AlternateView[AlternateView](../../com.aspose.email/alternateview) that represents the format to view an email message.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAppointmentClass() {#getAppointmentClass--}
```
public final int getAppointmentClass()
```


Указывает классификацию доступа для встречи.

**Returns:**
int
### getAppointmentHtml() {#getAppointmentHtml--}
```
public final String getAppointmentHtml()
```


Получает HTML календаря.

**Returns:**
java.lang.String - строковое значение календаря в формате HTML.
### getAppointmentText() {#getAppointmentText--}
```
public final String getAppointmentText()
```


Получает текст календаря.

**Returns:**
java.lang.String - строковое значение календаря в виде обычного текста.
### getAppointmentText(AppointmentFormattingOptions formattingOptions) {#getAppointmentText-com.aspose.email.AppointmentFormattingOptions-}
```
public final String getAppointmentText(AppointmentFormattingOptions formattingOptions)
```


Получает текст календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| formattingOptions | [AppointmentFormattingOptions](../../com.aspose.email/appointmentformattingoptions) | [AppointmentFormattingOptions](../../com.aspose.email/appointmentformattingoptions) который представляет параметры форматирования встречи. |

**Returns:**
java.lang.String - текстовое представление встречи.
### getAttachments() {#getAttachments--}
```
public final AttachmentCollection getAttachments()
```


Получает коллекцию вложений встречи.

**Returns:**
[AttachmentCollection](../../com.aspose.email/attachmentcollection)
### getAttendees() {#getAttendees--}
```
public final MailAddressCollection getAttendees()
```


Получает или задает участников.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCreatedDate() {#getCreatedDate--}
```
public final Date getCreatedDate()
```


Получает или задает дату и время создания информации календаря.

Значение: java.util.Date, представляющий дату и время создания.

**Returns:**
java.util.Date
### getDateTimeStamp() {#getDateTimeStamp--}
```
public final Date getDateTimeStamp()
```


Получает или задает дату/время создания экземпляра объекта iCalendar.

**Returns:**
java.util.Date
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Получает или задает описание.

**Returns:**
java.lang.String
### getEndDate() {#getEndDate--}
```
public final Date getEndDate()
```


Получает или задает конечную дату.

**Returns:**
java.util.Date
### getEndTimeZone() {#getEndTimeZone--}
```
public final String getEndTimeZone()
```


Конечный часовой пояс

**Returns:**
java.lang.String
### getFlags() {#getFlags--}
```
public final int getFlags()
```


Получает или задает флаги встречи.

**Returns:**
int
### getHtmlDescription() {#getHtmlDescription--}
```
public final String getHtmlDescription()
```


Получает или задает HTML-представление описания.

**Returns:**
java.lang.String
### getLastModifiedDate() {#getLastModifiedDate--}
```
public final Date getLastModifiedDate()
```


Получает или задает дату и время последнего изменения информации календаря.

Значение: java.util.Date, представляющий дату и время изменения.

**Returns:**
java.util.Date
### getLocation() {#getLocation--}
```
public final String getLocation()
```


Получает или задает местоположение.

**Returns:**
java.lang.String
### getMethodType() {#getMethodType--}
```
public final int getMethodType()
```


Получает или задает тип метода объекта iCalendar, связанный с объектом календаря.

**Returns:**
int
### getMicrosoftBusyStatus() {#getMicrosoftBusyStatus--}
```
public final int getMicrosoftBusyStatus()
```


Указывает статус BUSY встречи.

**Returns:**
int
### getMicrosoftImportance() {#getMicrosoftImportance--}
```
public final int getMicrosoftImportance()
```


Указывает важность встречи.

**Returns:**
int
### getMicrosoftIntendedStatus() {#getMicrosoftIntendedStatus--}
```
public final int getMicrosoftIntendedStatus()
```


Указывает статус INTENDED встречи.

**Returns:**
int
### getOptionalAttendees() {#getOptionalAttendees--}
```
public final MailAddressCollection getOptionalAttendees()
```


Получает необязательных участников.

Значение: коллекция адресов необязательных участников.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getOrganizer() {#getOrganizer--}
```
public final MailAddress getOrganizer()
```


Получает или задает организатора.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getRecurrence() {#getRecurrence--}
```
public final RecurrencePattern getRecurrence()
```


Получает или задает шаблон повторения.

Значение: шаблон повторения.

**Returns:**
[RecurrencePattern](../../com.aspose.email/recurrencepattern)
### getReminders() {#getReminders--}
```
public final AppointmentReminderCollection getReminders()
```


Содержит коллекцию объектов AppointmentReminder [AppointmentReminder](../../com.aspose.email/appointmentreminder).

**Returns:**
[AppointmentReminderCollection](../../com.aspose.email/appointmentremindercollection)
### getSequenceId() {#getSequenceId--}
```
public final String getSequenceId()
```


Получает идентификатор последовательности.

Значение: идентификатор последовательности.

**Returns:**
java.lang.String
### getStartDate() {#getStartDate--}
```
public final Date getStartDate()
```


Получает или задает дату начала.

**Returns:**
java.util.Date
### getStartTimeZone() {#getStartTimeZone--}
```
public final String getStartTimeZone()
```


Часовой пояс начала

**Returns:**
java.lang.String
### getStatus() {#getStatus--}
```
public final int getStatus()
```


Получает или задает общий статус или подтверждение для объекта.

**Returns:**
int
### getSummary() {#getSummary--}
```
public final String getSummary()
```


Получает или задает сводку.

**Returns:**
java.lang.String
### getTransparency() {#getTransparency--}
```
public final int getTransparency()
```


Указывает, будет ли это назначение видно в поиске доступности.

**Returns:**
int
### getUniqueId() {#getUniqueId--}
```
public final String getUniqueId()
```


Получает или задает строковое значение, содержащее GUID элемента календаря. В MS Exchange это свойство mapi PidLidGlobalObjectId.

Значение: уникальный идентификатор.

**Returns:**
java.lang.String
### getVersion() {#getVersion--}
```
public final String getVersion()
```


Получает версию файла ICS/VCS.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDescriptionHtml() {#isDescriptionHtml--}
```
public final boolean isDescriptionHtml()
```


Получает или задает значение, указывающее, находится ли описание в формате HTML.

**Returns:**
boolean
### load(InputStream stream) {#load-java.io.InputStream-}
```
public static Appointment load(InputStream stream)
```


Загружает [Appointment](../../com.aspose.email/appointment) из потока

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток для загрузки. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A read [Appointment](../../com.aspose.email/appointment)
### load(InputStream stream, boolean applyLocalTimeZone) {#load-java.io.InputStream-boolean-}
```
public static Appointment load(InputStream stream, boolean applyLocalTimeZone)
```


Загружает [Appointment](../../com.aspose.email/appointment) из потока

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток для загрузки. |
| applyLocalTimeZone | boolean | Преобразовать время в локальный часовой пояс. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A read [Appointment](../../com.aspose.email/appointment)
### load(InputStream stream, AppointmentLoadOptions options) {#load-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-}
```
public static Appointment load(InputStream stream, AppointmentLoadOptions options)
```


Загружает [Appointment](../../com.aspose.email/appointment) из потока

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток для загрузки. |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | Представляет параметры загрузки назначения |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A read [Appointment](../../com.aspose.email/appointment)
### load(String filePath) {#load-java.lang.String-}
```
public static Appointment load(String filePath)
```


Загружает [Appointment](../../com.aspose.email/appointment) из файла. Поддерживаемые форматы файлов: iCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A read [Appointment](../../com.aspose.email/appointment)
### load(String filePath, AppointmentLoadOptions options) {#load-java.lang.String-com.aspose.email.AppointmentLoadOptions-}
```
public static Appointment load(String filePath, AppointmentLoadOptions options)
```


Загружает [Appointment](../../com.aspose.email/appointment) из файла. Поддерживаемые форматы файлов: iCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу. |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | Представляет параметры загрузки встречи [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions). |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A read [Appointment](../../com.aspose.email/appointment).
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### requestApointment() {#requestApointment--}
```
public final AlternateView requestApointment()
```


Запрашивает встречу.

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - AlternateView[AlternateView](../../com.aspose.email/alternateview) that represents the format to view an email message.
### requestApointment(int seqId) {#requestApointment-int-}
```
public final AlternateView requestApointment(int seqId)
```


Запрашивает встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| seqId | int | Идентификатор последовательности. |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - AlternateView[AlternateView](../../com.aspose.email/alternateview) that represents the format to view an email message.
### requestApointmentByMethodType(int methodType) {#requestApointmentByMethodType-int-}
```
public final AlternateView requestApointmentByMethodType(int methodType)
```


Запрашивает встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| methodType | int | Тип метода. |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - AlternateView[AlternateView](../../com.aspose.email/alternateview) that represents the format to view an email message.
### resetTimeZone() {#resetTimeZone--}
```
public final void resetTimeZone()
```


Установить локальный часовой пояс

### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public final void save(OutputStream stream)
```


Сохраняет встречу в файл в формате iCalendar, используя параметры сохранения по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток для сохранения |

### save(OutputStream stream, AppointmentSaveOptions saveOptions) {#save-java.io.OutputStream-com.aspose.email.AppointmentSaveOptions-}
```
public final void save(OutputStream stream, AppointmentSaveOptions saveOptions)
```


Сохраняет встречу в поток с указанными параметрами сохранения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток для сохранения |
| saveOptions | [AppointmentSaveOptions](../../com.aspose.email/appointmentsaveoptions) | Параметры сохранения |

### save(OutputStream stream, int saveFormat) {#save-java.io.OutputStream-int-}
```
public final void save(OutputStream stream, int saveFormat)
```


Сохраняет встречу в поток в указанном формате, используя параметры сохранения по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток для сохранения |
| saveFormat | int | Формат сохранения |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Сохраняет встречу в файл в формате iCalendar, используя параметры сохранения по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу |

### save(String filePath, AppointmentSaveOptions saveOptions) {#save-java.lang.String-com.aspose.email.AppointmentSaveOptions-}
```
public final void save(String filePath, AppointmentSaveOptions saveOptions)
```


Сохраняет встречу в файл с указанными параметрами сохранения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу |
| saveOptions | [AppointmentSaveOptions](../../com.aspose.email/appointmentsaveoptions) | Параметры сохранения |

### save(String filePath, int saveFormat) {#save-java.lang.String-int-}
```
public final void save(String filePath, int saveFormat)
```


Сохраняет встречу в файл в указанном формате, используя параметры сохранения по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу |
| saveFormat | int | Формат сохранения |

### setAppointmentClass(int value) {#setAppointmentClass-int-}
```
public final void setAppointmentClass(int value)
```


Указывает классификацию доступа для встречи.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setAttendees(MailAddressCollection value) {#setAttendees-com.aspose.email.MailAddressCollection-}
```
public final void setAttendees(MailAddressCollection value)
```


Получает или задает участников.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setCreatedDate(Date value) {#setCreatedDate-java.util.Date-}
```
public final void setCreatedDate(Date value)
```


Получает или задает дату и время создания информации календаря.

Значение: java.util.Date, представляющий дату и время создания.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setDateTimeStamp(Date value) {#setDateTimeStamp-java.util.Date-}
```
public final void setDateTimeStamp(Date value)
```


Получает или задает дату/время создания экземпляра объекта iCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setDescription(String value) {#setDescription-java.lang.String-}
```
public final void setDescription(String value)
```


Получает или задает описание.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setDescriptionHtml(boolean value) {#setDescriptionHtml-boolean-}
```
public final void setDescriptionHtml(boolean value)
```


Получает или задает значение, указывающее, находится ли описание в формате HTML.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setEndDate(Date value) {#setEndDate-java.util.Date-}
```
public final void setEndDate(Date value)
```


Получает или задает конечную дату.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setEndTimeZone(String value) {#setEndTimeZone-java.lang.String-}
```
public final void setEndTimeZone(String value)
```


Конечный часовой пояс

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setFlags(int value) {#setFlags-int-}
```
public final void setFlags(int value)
```


Получает или задает флаги встречи.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setHtmlDescription(String value) {#setHtmlDescription-java.lang.String-}
```
public final void setHtmlDescription(String value)
```


Получает или задает HTML-представление описания.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setLastModifiedDate(Date value) {#setLastModifiedDate-java.util.Date-}
```
public final void setLastModifiedDate(Date value)
```


Получает или задает дату и время последнего изменения информации календаря.

Значение: java.util.Date, представляющий дату и время изменения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setLocation(String value) {#setLocation-java.lang.String-}
```
public final void setLocation(String value)
```


Получает или задает местоположение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setMethodType(int value) {#setMethodType-int-}
```
public final void setMethodType(int value)
```


Получает или задает тип метода объекта iCalendar, связанный с объектом календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setMicrosoftBusyStatus(int value) {#setMicrosoftBusyStatus-int-}
```
public final void setMicrosoftBusyStatus(int value)
```


Указывает статус BUSY встречи.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setMicrosoftImportance(int value) {#setMicrosoftImportance-int-}
```
public final void setMicrosoftImportance(int value)
```


Указывает важность встречи.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setMicrosoftIntendedStatus(int value) {#setMicrosoftIntendedStatus-int-}
```
public final void setMicrosoftIntendedStatus(int value)
```


Указывает статус INTENDED встречи.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setOrganizer(MailAddress value) {#setOrganizer-com.aspose.email.MailAddress-}
```
public final void setOrganizer(MailAddress value)
```


Получает или задает организатора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setRecurrence(RecurrencePattern value) {#setRecurrence-com.aspose.email.RecurrencePattern-}
```
public final void setRecurrence(RecurrencePattern value)
```


Получает или задает шаблон повторения.

Значение: шаблон повторения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [RecurrencePattern](../../com.aspose.email/recurrencepattern) |  |

### setStartDate(Date value) {#setStartDate-java.util.Date-}
```
public final void setStartDate(Date value)
```


Получает или задает дату начала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setStartTimeZone(String value) {#setStartTimeZone-java.lang.String-}
```
public final void setStartTimeZone(String value)
```


Часовой пояс начала

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setStatus(int value) {#setStatus-int-}
```
public final void setStatus(int value)
```


Получает или задает общий статус или подтверждение для объекта.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSummary(String value) {#setSummary-java.lang.String-}
```
public final void setSummary(String value)
```


Получает или задает сводку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTimeZone(String tzName) {#setTimeZone-java.lang.String-}
```
public final void setTimeZone(String tzName)
```


Установить часовой пояс

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tzName | java.lang.String | Название часового пояса, например "America/New\_York" |

### setTransparency(int value) {#setTransparency-int-}
```
public final void setTransparency(int value)
```


Указывает, будет ли это назначение видно в поиске доступности.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUniqueId(String value) {#setUniqueId-java.lang.String-}
```
public final void setUniqueId(String value)
```


Получает или задает строковое значение, содержащее GUID элемента календаря. В MS Exchange это свойство mapi PidLidGlobalObjectId.

Значение: уникальный идентификатор.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### toMailMessage() {#toMailMessage--}
```
public final MailMessage toMailMessage()
```


Преобразует элемент ICalendar (.ics) в сообщение MIME (.eml).

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) that represents email in MIME format.
### toMailMessage(int action) {#toMailMessage-int-}
```
public final MailMessage toMailMessage(int action)
```


Преобразует элемент ICalendar (.ics) в сообщение MIME (.eml).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| action | int | Параметр [AppointmentAction](../../com.aspose.email/appointmentaction). |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage)
### toMailMessage(int action, int seqId) {#toMailMessage-int-int-}
```
public final MailMessage toMailMessage(int action, int seqId)
```


Преобразует элемент ICalendar (.ics) в сообщение MIME (.eml).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| action | int | Параметр [AppointmentAction](../../com.aspose.email/appointmentaction). |
| seqId | int | Идентификатор последовательности. Определяет номер последовательности ревизий компонента календаря в серии ревизий. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage)
### toMapiMessage() {#toMapiMessage--}
```
public final MapiMessage toMapiMessage()
```


Преобразует элемент ICalendar (.ics) в сообщение MAPI (.msg).

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - 
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### updateAppointment() {#updateAppointment--}
```
public final AlternateView updateAppointment()
```


Обновляет встречу.

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - AlternateView[AlternateView](../../com.aspose.email/alternateview) that represents the format to view an email message.
### updateAppointment(int seqId) {#updateAppointment-int-}
```
public final AlternateView updateAppointment(int seqId)
```


Обновляет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| seqId | int | Идентификатор последовательности. |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - AlternateView[AlternateView](../../com.aspose.email/alternateview) that represents the format to view an email message.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

