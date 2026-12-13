---
title: Appointment
second_title: Aspose.Email for Java API Reference
description: Represents a calendar event such as a meeting or an appointment that can be read from and saved to iCalendar ICS or Outlook MSG or sent by email as a meeting request.
type: docs
weight: 33
url: /java/com.aspose.email/appointment/
---

**Inheritance:**
java.lang.Object
```
public class Appointment
```

Represents a calendar event, such as a meeting or an appointment, that can be read from and saved to iCalendar (ICS) or Outlook MSG, or sent by email as a meeting request.

Use \#load(String).load(String) to read an event from an .ics file or stream and \#save(String).save(String) to write it. To send a meeting request, add the view returned by \#requestApointment().requestApointment() to a [MailMessage](../../com.aspose.email/mailmessage), or call \#toMailMessage().toMailMessage().

The lifetime of a meeting is covered by three methods: \#requestApointment().requestApointment() invites the attendees, \#updateAppointment().updateAppointment() tells them about a change, and \#cancelAppointment().cancelAppointment() calls the meeting off. Each of them raises the sequence number so that the recipients can tell the revisions apart.

A calendar may hold more than one event. \#load(String).load(String) returns only the first one, so use [CalendarReader](../../com.aspose.email/calendarreader) to read them all and [CalendarWriter](../../com.aspose.email/calendarwriter) to write several events into a single file.

Set \#getRecurrence().getRecurrence() to turn the event into a repeating series, and add [AppointmentReminder](../../com.aspose.email/appointmentreminder) objects to \#getReminders().getReminders() to have the calendar application alert the user before it starts.

This example demonstrates how to add a calendar to an E-Mail message.

```

 MailMessage msg = new MailMessage();

 //attendees for the event
 MailAddressCollection attendees = new MailAddressCollection();
 attendees.addMailAddress(new MailAddress("person1@domain.com"));
 attendees.addMailAddress(new MailAddress("person2@domain.com"));
 attendees.addMailAddress(new MailAddress("person3@domain.com"));

 //create appointment
 java.util.Date startDate = new java.util.GregorianCalendar(2006, java.util.Calendar.JULY, 17, 13, 0, 0).getTime();
 java.util.Date endDate = new java.util.GregorianCalendar(2006, java.util.Calendar.JULY, 17, 14, 0, 0).getTime();
 Appointment app = new Appointment("Room 112", startDate, endDate,
         new MailAddress("somebody@domain.com"), attendees);
 app.setSummary("Release Meeting");
 app.setDescription("Discuss for the next release");

 //add calendar to the message
 msg.addAlternateView(app.requestApointment());

 //send the email message
 SmtpClient smtp = new SmtpClient("smtp.server.com", 25, "user", "password");
 smtp.send(msg);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [Appointment(String location, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)](#Appointment-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-) | Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class with the location, time, organizer and attendees of the event. |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-) | Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class with the location, summary, description, time, organizer and attendees of the event. |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-) | Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class with an explicit unique identifier. |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, RecurrencePattern recurrencePattern)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-com.aspose.email.RecurrencePattern-) | Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class for a recurring event. |
| [Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid, RecurrencePattern recurrencePattern)](#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-com.aspose.email.RecurrencePattern-) | Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class for a recurring event with an explicit unique identifier. |
## Methods

| Method | Description |
| --- | --- |
| [cancelAppointment()](#cancelAppointment--) | Creates a cancellation of this meeting (iCalendar METHOD:CANCEL) to send to its attendees. |
| [cancelAppointment(int seqId)](#cancelAppointment-int-) | Creates a cancellation of this meeting (iCalendar METHOD:CANCEL) with the specified sequence number. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAppointmentClass()](#getAppointmentClass--) | Specifies the access classification for the appointment. |
| [getAppointmentHtml()](#getAppointmentHtml--) | Returns the details of the appointment as HTML. |
| [getAppointmentText()](#getAppointmentText--) | Returns the details of the appointment as plain text. |
| [getAppointmentText(AppointmentFormattingOptions formattingOptions)](#getAppointmentText-com.aspose.email.AppointmentFormattingOptions-) | Returns the details of the appointment, formatted with the specified templates. |
| [getAttachments()](#getAttachments--) | Gets the files attached to the event. |
| [getAttendees()](#getAttendees--) | Gets the attendees of the event, except the optional ones, which are in \#getOptionalAttendees().getOptionalAttendees(). |
| [getClass()](#getClass--) |  |
| [getCreatedDate()](#getCreatedDate--) | Gets the date and time the event was created (the iCalendar CREATED property). |
| [getDateTimeStamp()](#getDateTimeStamp--) | Gets the date and time the iCalendar object was created (the iCalendar DTSTAMP property). |
| [getDescription()](#getDescription--) | Gets the plain-text description of the event. |
| [getEndDate()](#getEndDate--) | Gets the end date and time of the event. |
| [getEndTimeZone()](#getEndTimeZone--) | Gets the time zone of the end of the event. |
| [getFlags()](#getFlags--) | Gets the flags of the event, such as whether it lasts all day. |
| [getHtmlDescription()](#getHtmlDescription--) | Gets the HTML version of the description. |
| [getLastModifiedDate()](#getLastModifiedDate--) | Gets the date and time the event was last modified (the iCalendar LAST-MODIFIED property). |
| [getLocation()](#getLocation--) | Gets the location of the event. |
| [getMSProperties()](#getMSProperties--) | Gets the Microsoft-specific properties of the event (those whose names start with X-MICROSOFT), keyed by property name. |
| [getMethodType()](#getMethodType--) | Gets the iCalendar METHOD of the event, such as a request or a cancellation. |
| [getMicrosoftBusyStatus()](#getMicrosoftBusyStatus--) | Gets how the time of the event is shown in the calendar of the organizer, such as busy or free (the X-MICROSOFT-CDO-BUSYSTATUS property). |
| [getMicrosoftImportance()](#getMicrosoftImportance--) | Gets the importance of the event (the X-MICROSOFT-CDO-IMPORTANCE property). |
| [getMicrosoftIntendedStatus()](#getMicrosoftIntendedStatus--) | Gets how the organizer wants attendees to show the time of the meeting, such as busy or free (the X-MICROSOFT-CDO-INTENDEDSTATUS property). |
| [getOptionalAttendees()](#getOptionalAttendees--) | Gets the optional attendees of the event (those with ROLE=OPT-PARTICIPANT). |
| [getOrganizer()](#getOrganizer--) | Gets the organizer of the event. |
| [getProductId()](#getProductId--) | Gets the identifier of the product that created the event (the iCalendar PRODID property). |
| [getRecurrence()](#getRecurrence--) | Gets the recurrence pattern of the event, or  null  if it does not repeat. |
| [getReminders()](#getReminders--) | Gets the reminders (alarms) of the event. |
| [getSequenceId()](#getSequenceId--) | Gets the revision sequence number of the event (the iCalendar SEQUENCE property), as read from the source. |
| [getStartDate()](#getStartDate--) | Gets the start date and time of the event. |
| [getStartTimeZone()](#getStartTimeZone--) | Gets the time zone of the start of the event. |
| [getStatus()](#getStatus--) | Gets the status of the event, such as tentative or confirmed (the iCalendar STATUS property). |
| [getSummary()](#getSummary--) | Gets the summary (subject) of the event. |
| [getTransparency()](#getTransparency--) | Gets whether the event blocks time in free/busy searches (the iCalendar TRANSP property). |
| [getUniqueId()](#getUniqueId--) | Gets the unique identifier of the event (the iCalendar UID property). |
| [getVersion()](#getVersion--) | Gets the version of the calendar the event was read from: 2.0 for iCalendar (ICS), 1.0 for vCalendar (VCS). |
| [hashCode()](#hashCode--) |  |
| [load(InputStream stream)](#load-java.io.InputStream-) | Loads an appointment from a stream of iCalendar (ICS) data. |
| [load(InputStream stream, boolean applyLocalTimeZone)](#load-java.io.InputStream-boolean-) | Loads an appointment from a stream of iCalendar (ICS) data, optionally converting its times to the local time zone. |
| [load(InputStream stream, AppointmentLoadOptions options)](#load-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-) | Loads an appointment from a stream of iCalendar (ICS) data with the specified options. |
| [load(String filePath)](#load-java.lang.String-) | Loads an appointment from an iCalendar (ICS) file. |
| [load(String filePath, AppointmentLoadOptions options)](#load-java.lang.String-com.aspose.email.AppointmentLoadOptions-) | Loads an appointment from an iCalendar (ICS) file with the specified options. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [requestApointment()](#requestApointment--) | Creates a meeting request for this appointment, with the METHOD set in \#getMethodType().getMethodType() and sequence number 0. |
| [requestApointment(int seqId)](#requestApointment-int-) | Creates a meeting request for this appointment with the specified sequence number. |
| [requestApointmentByMethodType(int methodType)](#requestApointmentByMethodType-int-) | Creates a meeting request for this appointment with the specified iCalendar METHOD. |
| [resetTimeZone()](#resetTimeZone--) | Sets the start and end time zones of the event to the local time zone of the computer. |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Saves the appointment to a stream in iCalendar (ICS) format. |
| [save(OutputStream stream, AppointmentSaveOptions saveOptions)](#save-java.io.OutputStream-com.aspose.email.AppointmentSaveOptions-) | Saves the appointment to a stream with the specified options. |
| [save(OutputStream stream, int saveFormat)](#save-java.io.OutputStream-int-) | Saves the appointment to a stream in the specified format, with default options. |
| [save(String filePath)](#save-java.lang.String-) | Saves the appointment to an iCalendar (ICS) file. |
| [save(String filePath, AppointmentSaveOptions saveOptions)](#save-java.lang.String-com.aspose.email.AppointmentSaveOptions-) | Saves the appointment to a file with the specified options. |
| [save(String filePath, int saveFormat)](#save-java.lang.String-int-) | Saves the appointment to a file in the specified format, with default options. |
| [setAppointmentClass(int value)](#setAppointmentClass-int-) | Specifies the access classification for the appointment. |
| [setAttendees(MailAddressCollection value)](#setAttendees-com.aspose.email.MailAddressCollection-) | Sets the attendees of the event, except the optional ones, which are in \#getOptionalAttendees().getOptionalAttendees(). |
| [setCreatedDate(Date value)](#setCreatedDate-java.util.Date-) | Sets the date and time the event was created (the iCalendar CREATED property). |
| [setDateTimeStamp(Date value)](#setDateTimeStamp-java.util.Date-) | Sets the date and time the iCalendar object was created (the iCalendar DTSTAMP property). |
| [setDescription(String value)](#setDescription-java.lang.String-) | Sets the plain-text description of the event. |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | Sets the end date and time of the event. |
| [setEndTimeZone(String value)](#setEndTimeZone-java.lang.String-) | Sets the time zone of the end of the event. |
| [setFlags(int value)](#setFlags-int-) | Sets the flags of the event, such as whether it lasts all day. |
| [setHtmlDescription(String value)](#setHtmlDescription-java.lang.String-) | Sets the HTML version of the description. |
| [setLastModifiedDate(Date value)](#setLastModifiedDate-java.util.Date-) | Sets the date and time the event was last modified (the iCalendar LAST-MODIFIED property). |
| [setLocation(String value)](#setLocation-java.lang.String-) | Sets the location of the event. |
| [setMethodType(int value)](#setMethodType-int-) | Sets the iCalendar METHOD of the event, such as a request or a cancellation. |
| [setMicrosoftBusyStatus(int value)](#setMicrosoftBusyStatus-int-) | Sets how the time of the event is shown in the calendar of the organizer, such as busy or free (the X-MICROSOFT-CDO-BUSYSTATUS property). |
| [setMicrosoftImportance(int value)](#setMicrosoftImportance-int-) | Sets the importance of the event (the X-MICROSOFT-CDO-IMPORTANCE property). |
| [setMicrosoftIntendedStatus(int value)](#setMicrosoftIntendedStatus-int-) | Sets how the organizer wants attendees to show the time of the meeting, such as busy or free (the X-MICROSOFT-CDO-INTENDEDSTATUS property). |
| [setOrganizer(MailAddress value)](#setOrganizer-com.aspose.email.MailAddress-) | Sets the organizer of the event. |
| [setProductId(String value)](#setProductId-java.lang.String-) | Sets the identifier of the product that created the event (the iCalendar PRODID property). |
| [setRecurrence(RecurrencePattern value)](#setRecurrence-com.aspose.email.RecurrencePattern-) | Sets the recurrence pattern of the event, or  null  if it does not repeat. |
| [setStartDate(Date value)](#setStartDate-java.util.Date-) | Sets the start date and time of the event. |
| [setStartTimeZone(String value)](#setStartTimeZone-java.lang.String-) | Sets the time zone of the start of the event. |
| [setStatus(int value)](#setStatus-int-) | Sets the status of the event, such as tentative or confirmed (the iCalendar STATUS property). |
| [setSummary(String value)](#setSummary-java.lang.String-) | Sets the summary (subject) of the event. |
| [setTimeZone(String tzName)](#setTimeZone-java.lang.String-) | Sets both the start and the end time zone of the event. |
| [setTransparency(int value)](#setTransparency-int-) | Sets whether the event blocks time in free/busy searches (the iCalendar TRANSP property). |
| [setUniqueId(String value)](#setUniqueId-java.lang.String-) | Sets the unique identifier of the event (the iCalendar UID property). |
| [toMailMessage()](#toMailMessage--) | Creates an email message that carries this appointment as a meeting request. |
| [toMailMessage(int action)](#toMailMessage-int-) | Creates an email message that carries this appointment as a meeting request, update or cancellation. |
| [toMailMessage(int action, int seqId)](#toMailMessage-int-int-) | Creates an email message that carries this appointment as a meeting request, update or cancellation. |
| [toMapiMessage()](#toMapiMessage--) | Converts the appointment to an Outlook message, which can then be saved as an .msg file. |
| [toString()](#toString--) |  |
| [updateAppointment()](#updateAppointment--) | Creates an update of this meeting to send to its attendees. |
| [updateAppointment(int seqId)](#updateAppointment-int-) | Creates an update of this meeting with the specified sequence number. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Appointment(String location, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees) {#Appointment-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-}
```
public Appointment(String location, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)
```


Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class with the location, time, organizer and attendees of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| location | java.lang.String | The location of the event. |
| startDate | java.util.Date | The start date and time of the event. |
| endDate | java.util.Date | The end date and time of the event. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | The organizer of the event. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | The attendees of the event. |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees)
```


Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class with the location, summary, description, time, organizer and attendees of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| location | java.lang.String | The location of the event. |
| summary | java.lang.String | The summary (subject) of the event. |
| description | java.lang.String | The plain-text description of the event. |
| startDate | java.util.Date | The start date and time of the event. |
| endDate | java.util.Date | The end date and time of the event. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | The organizer of the event. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | The attendees of the event. |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid)
```


Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class with an explicit unique identifier.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| location | java.lang.String | The location of the event. |
| summary | java.lang.String | The summary (subject) of the event. |
| description | java.lang.String | The plain-text description of the event. |
| startDate | java.util.Date | The start date and time of the event. |
| endDate | java.util.Date | The end date and time of the event. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | The organizer of the event. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | The attendees of the event. |
| uid | java.lang.String | The unique identifier of the event (the iCalendar UID property). |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, RecurrencePattern recurrencePattern) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-com.aspose.email.RecurrencePattern-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, RecurrencePattern recurrencePattern)
```


Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class for a recurring event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| location | java.lang.String | The location of the event. |
| summary | java.lang.String | The summary (subject) of the event. |
| description | java.lang.String | The plain-text description of the event. |
| startDate | java.util.Date | The start date and time of the event. |
| endDate | java.util.Date | The end date and time of the event. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | The organizer of the event. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | The attendees of the event. |
| recurrencePattern | [RecurrencePattern](../../com.aspose.email/recurrencepattern) | The recurrence pattern of the event, or  null  for a single occurrence. |

### Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid, RecurrencePattern recurrencePattern) {#Appointment-java.lang.String-java.lang.String-java.lang.String-java.util.Date-java.util.Date-com.aspose.email.MailAddress-com.aspose.email.MailAddressCollection-java.lang.String-com.aspose.email.RecurrencePattern-}
```
public Appointment(String location, String summary, String description, Date startDate, Date endDate, MailAddress organizer, MailAddressCollection attendees, String uid, RecurrencePattern recurrencePattern)
```


Initializes a new instance of the [Appointment](../../com.aspose.email/appointment) class for a recurring event with an explicit unique identifier.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| location | java.lang.String | The location of the event. |
| summary | java.lang.String | The summary (subject) of the event. |
| description | java.lang.String | The plain-text description of the event. |
| startDate | java.util.Date | The start date and time of the event. |
| endDate | java.util.Date | The end date and time of the event. |
| organizer | [MailAddress](../../com.aspose.email/mailaddress) | The organizer of the event. |
| attendees | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | The attendees of the event. |
| uid | java.lang.String | The unique identifier of the event (the iCalendar UID property). |
| recurrencePattern | [RecurrencePattern](../../com.aspose.email/recurrencepattern) | The recurrence pattern of the event, or  null  for a single occurrence. |

### cancelAppointment() {#cancelAppointment--}
```
public final AlternateView cancelAppointment()
```


Creates a cancellation of this meeting (iCalendar METHOD:CANCEL) to send to its attendees.

The cancellation gets sequence number 2. Use the overload with a sequence number to set it explicitly.

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### cancelAppointment(int seqId) {#cancelAppointment-int-}
```
public final AlternateView cancelAppointment(int seqId)
```


Creates a cancellation of this meeting (iCalendar METHOD:CANCEL) with the specified sequence number.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| seqId | int | The sequence number to write (the iCalendar SEQUENCE property). |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAppointmentClass() {#getAppointmentClass--}
```
public final int getAppointmentClass()
```


Specifies the access classification for the appointment.

**Returns:**
int
### getAppointmentHtml() {#getAppointmentHtml--}
```
public final String getAppointmentHtml()
```


Returns the details of the appointment as HTML.

Use this method to show the details of the event in a web page or in the HTML body of a message. For plain text, use \#getAppointmentText().getAppointmentText().

**Returns:**
java.lang.String - \#getHtmlDescription().getHtmlDescription() if it is set; otherwise the title, organizer, start and end time, time zone, location and description, formatted with the templates of [AppointmentFormattingOptions.createAsHtml()](../../com.aspose.email/appointmentformattingoptions\#createAsHtml--).
### getAppointmentText() {#getAppointmentText--}
```
public final String getAppointmentText()
```


Returns the details of the appointment as plain text.

**Returns:**
java.lang.String - The title, organizer, start and end time, time zone, location and description of the appointment, formatted with the default plain-text templates.
### getAppointmentText(AppointmentFormattingOptions formattingOptions) {#getAppointmentText-com.aspose.email.AppointmentFormattingOptions-}
```
public final String getAppointmentText(AppointmentFormattingOptions formattingOptions)
```


Returns the details of the appointment, formatted with the specified templates.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| formattingOptions | [AppointmentFormattingOptions](../../com.aspose.email/appointmentformattingoptions) | The templates to format the details with. Use [AppointmentFormattingOptions.createAsHtml()](../../com.aspose.email/appointmentformattingoptions\#createAsHtml--) to get HTML. |

**Returns:**
java.lang.String - The title, organizer, start and end time, time zone, location and description of the appointment.
### getAttachments() {#getAttachments--}
```
public final AttachmentCollection getAttachments()
```


Gets the files attached to the event.

The collection has no setter, but its contents can be changed, so attachments are added to the collection returned here rather than by assigning a new one.

**Returns:**
[AttachmentCollection](../../com.aspose.email/attachmentcollection) - An [AttachmentCollection](../../com.aspose.email/attachmentcollection) with the files that belong to the event.
### getAttendees() {#getAttendees--}
```
public final MailAddressCollection getAttendees()
```


Gets the attendees of the event, except the optional ones, which are in \#getOptionalAttendees().getOptionalAttendees().

The attendees are the recipients of the meeting request produced by \#requestApointment().requestApointment(). The optional participants are kept apart in \#getOptionalAttendees().getOptionalAttendees().

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection) - A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) with the required participants of the event. Each of them is written as an iCalendar ATTENDEE property.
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


Gets the date and time the event was created (the iCalendar CREATED property).

**Returns:**
java.util.Date - The java.util.Date that represents creation date and time.
### getDateTimeStamp() {#getDateTimeStamp--}
```
public final Date getDateTimeStamp()
```


Gets the date and time the iCalendar object was created (the iCalendar DTSTAMP property).

Together with \#getSequenceId().getSequenceId(), this value tells a recipient which of two messages about the same event is the more recent one.

**Returns:**
java.util.Date - The moment this revision of the event was produced, in UTC.
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the plain-text description of the event.

Line breaks are translated between the escaped form used in iCalendar and the line terminator of the current platform, so the text can be used as it is. For a formatted description, set \#getHtmlDescription().getHtmlDescription() as well.

**Returns:**
java.lang.String - The body text of the event, written to the iCalendar DESCRIPTION property.
### getEndDate() {#getEndDate--}
```
public final Date getEndDate()
```


Gets the end date and time of the event.

**Returns:**
java.util.Date - The moment the event ends, in the time zone given by \#getEndTimeZone().getEndTimeZone(), written to the iCalendar DTEND property.
### getEndTimeZone() {#getEndTimeZone--}
```
public final String getEndTimeZone()
```


Gets the time zone of the end of the event.

Accepts an IANA time zone name, such as  America/New\_York , or a Windows time zone ID, such as  Eastern Standard Time . Whichever form is assigned, the identifier is normalized, so the value read back may differ from the one that was set.

Use \#setTimeZone(String).setTimeZone(String) to set the start and the end time zone at once, or \#resetTimeZone().resetTimeZone() to set both to the time zone of the computer.

**Returns:**
java.lang.String - The identifier of the time zone \#getEndDate().getEndDate() is expressed in, or  null  when the event carries no time zone.
### getFlags() {#getFlags--}
```
public final int getFlags()
```


Gets the flags of the event, such as whether it lasts all day.

This example marks the event as an all-day one.

```

 appointment.setFlags(AppointmentFlags.AllDayEvent);
 
```

**Returns:**
int - A combination of [AppointmentFlags](../../com.aspose.email/appointmentflags) values; the default is  AppointmentFlags.None .
### getHtmlDescription() {#getHtmlDescription--}
```
public final String getHtmlDescription()
```


Gets the HTML version of the description.

When this property is set, \#getAppointmentHtml().getAppointmentHtml() returns it unchanged instead of building the details from the other properties. Set \#getDescription().getDescription() as well, so that applications which cannot display HTML still show the text.

**Returns:**
java.lang.String - The body text of the event as HTML markup.
### getLastModifiedDate() {#getLastModifiedDate--}
```
public final Date getLastModifiedDate()
```


Gets the date and time the event was last modified (the iCalendar LAST-MODIFIED property).

**Returns:**
java.util.Date - The java.util.Date that represents modification date and time.
### getLocation() {#getLocation--}
```
public final String getLocation()
```


Gets the location of the event.

**Returns:**
java.lang.String - The place where the event is held, for example a room name or an address, written to the iCalendar LOCATION property.
### getMSProperties() {#getMSProperties--}
```
public final System.Collections.Generic.Dictionary<String,String> getMSProperties()
```


Gets the Microsoft-specific properties of the event (those whose names start with X-MICROSOFT), keyed by property name.

The properties that have a counterpart in this class, such as \#getMicrosoftBusyStatus().getMicrosoftBusyStatus() and \#getMicrosoftImportance().getMicrosoftImportance(), are easier to read and write through those members. Use this dictionary for the extensions that have none.

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,java.lang.String> - A dictionary whose keys are property names, such as "X-MICROSOFT-CDO-ALLDAYEVENT", and whose values are the raw property values read from the calendar.
### getMethodType() {#getMethodType--}
```
public final int getMethodType()
```


Gets the iCalendar METHOD of the event, such as a request or a cancellation. The default for a new appointment is  AppointmentMethodType.Request .

A method set in [AppointmentIcsSaveOptions.getMethodType()](../../com.aspose.email/appointmenticssaveoptions\#getMethodType--) takes precedence over this value when the event is saved.

**Returns:**
int - An [AppointmentMethodType](../../com.aspose.email/appointmentmethodtype) value that says what the event is for.
### getMicrosoftBusyStatus() {#getMicrosoftBusyStatus--}
```
public final int getMicrosoftBusyStatus()
```


Gets how the time of the event is shown in the calendar of the organizer, such as busy or free (the X-MICROSOFT-CDO-BUSYSTATUS property).

**Returns:**
int - An [MSBusyStatus](../../com.aspose.email/msbusystatus) value; the default for a new appointment is  MSBusyStatus.NotDefined .
### getMicrosoftImportance() {#getMicrosoftImportance--}
```
public final int getMicrosoftImportance()
```


Gets the importance of the event (the X-MICROSOFT-CDO-IMPORTANCE property).

**Returns:**
int - An [MSImportance](../../com.aspose.email/msimportance) value; the default for a new appointment is  MSImportance.NotDefined .
### getMicrosoftIntendedStatus() {#getMicrosoftIntendedStatus--}
```
public final int getMicrosoftIntendedStatus()
```


Gets how the organizer wants attendees to show the time of the meeting, such as busy or free (the X-MICROSOFT-CDO-INTENDEDSTATUS property).

**Returns:**
int - An [MSIntendedStatus](../../com.aspose.email/msintendedstatus) value; the default for a new appointment is  MSIntendedStatus.NotDefined .
### getOptionalAttendees() {#getOptionalAttendees--}
```
public final MailAddressCollection getOptionalAttendees()
```


Gets the optional attendees of the event (those with ROLE=OPT-PARTICIPANT).

The collection has no setter, but its contents can be changed, so optional attendees are added to the collection returned here rather than by assigning a new one.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection) - A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) with the participants whose presence is welcome but not required.
### getOrganizer() {#getOrganizer--}
```
public final MailAddress getOrganizer()
```


Gets the organizer of the event.

The organizer receives the replies of the attendees and is the only participant allowed to send updates or cancellations for the event.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress) - The [MailAddress](../../com.aspose.email/mailaddress) of the user who owns the event, written to the iCalendar ORGANIZER property.
### getProductId() {#getProductId--}
```
public final String getProductId()
```


Gets the identifier of the product that created the event (the iCalendar PRODID property).

**Returns:**
java.lang.String - A string that names the application which produced the calendar, for example "-//Aspose Ltd//iCalendar Builder//EN".
### getRecurrence() {#getRecurrence--}
```
public final RecurrencePattern getRecurrence()
```


Gets the recurrence pattern of the event, or  null  if it does not repeat.

\#getStartDate().getStartDate() and \#getEndDate().getEndDate() define the first occurrence of the series; the pattern defines the ones that follow.

This example makes the event repeat every week for ten weeks.

```

 // Repeat once a week, ten times in all
 appointment.setRecurrence(new WeeklyRecurrencePattern(10, 1));
 
```

**Returns:**
[RecurrencePattern](../../com.aspose.email/recurrencepattern) - A [RecurrencePattern](../../com.aspose.email/recurrencepattern) that describes how the event repeats, or  null  for a single occurrence.
### getReminders() {#getReminders--}
```
public final AppointmentReminderCollection getReminders()
```


Gets the reminders (alarms) of the event.

The collection has no setter, but its contents can be changed. An event may carry several reminders, each with its own action and trigger.

```

 appointment.getReminders().addItem(AppointmentReminder.getDefault15MinReminder());
 
```

**Returns:**
[AppointmentReminderCollection](../../com.aspose.email/appointmentremindercollection) - An [AppointmentReminderCollection](../../com.aspose.email/appointmentremindercollection) with the alarms of the event, which is empty for a new appointment.
### getSequenceId() {#getSequenceId--}
```
public final String getSequenceId()
```


Gets the revision sequence number of the event (the iCalendar SEQUENCE property), as read from the source.

The property is read-only for callers; the number written to a file or a message is chosen by the save options or by the overload of \#requestApointment(int).requestApointment(int) that takes a sequence number.

**Returns:**
java.lang.String - The revision number of the event, as a string, or  null  when the source had none.
### getStartDate() {#getStartDate--}
```
public final Date getStartDate()
```


Gets the start date and time of the event.

**Returns:**
java.util.Date - The moment the event begins, in the time zone given by \#getStartTimeZone().getStartTimeZone(), written to the iCalendar DTSTART property.
### getStartTimeZone() {#getStartTimeZone--}
```
public final String getStartTimeZone()
```


Gets the time zone of the start of the event.

Accepts an IANA time zone name, such as  America/New\_York , or a Windows time zone ID, such as  Eastern Standard Time . Whichever form is assigned, the identifier is normalized, so the value read back may differ from the one that was set.

Use \#setTimeZone(String).setTimeZone(String) to set the start and the end time zone at once, or \#resetTimeZone().resetTimeZone() to set both to the time zone of the computer.

**Returns:**
java.lang.String - The identifier of the time zone \#getStartDate().getStartDate() is expressed in, or  null  when the event carries no time zone.
### getStatus() {#getStatus--}
```
public final int getStatus()
```


Gets the status of the event, such as tentative or confirmed (the iCalendar STATUS property). The default for a new appointment is  AppointmentStatus.Tentative .

\#cancelAppointment().cancelAppointment() sets the status to  AppointmentStatus.Cancelled  in the cancellation it produces, so there is no need to set it by hand when calling off a meeting.

**Returns:**
int - An [AppointmentStatus](../../com.aspose.email/appointmentstatus) value describing the state of the event itself.
### getSummary() {#getSummary--}
```
public final String getSummary()
```


Gets the summary (subject) of the event.

**Returns:**
java.lang.String - A short title for the event, which calendar applications show in the day view and use as the subject of a meeting request. It is written to the iCalendar SUMMARY property.
### getTransparency() {#getTransparency--}
```
public final int getTransparency()
```


Gets whether the event blocks time in free/busy searches (the iCalendar TRANSP property). The default for a new appointment is  AppointmentTransparency.Opaque .

This is the standard iCalendar way of showing availability. Microsoft Outlook and Exchange use \#getMicrosoftBusyStatus().getMicrosoftBusyStatus() instead, which distinguishes further states such as tentative and out of office.

**Returns:**
int -  AppointmentTransparency.Opaque  to take up the time, or  AppointmentTransparency.Transparent  to leave it available.
### getUniqueId() {#getUniqueId--}
```
public final String getUniqueId()
```


Gets the unique identifier of the event (the iCalendar UID property). In Microsoft Exchange it corresponds to the PidLidGlobalObjectId MAPI property.

All copies of the same event share this identifier, which is how an update or a cancellation is matched to the event it refers to. Keep it unchanged when resending an event, and give a new event an identifier of its own.

**Returns:**
java.lang.String - A globally unique identifier of the event.
### getVersion() {#getVersion--}
```
public final String getVersion()
```


Gets the version of the calendar the event was read from: 2.0 for iCalendar (ICS), 1.0 for vCalendar (VCS).

**Returns:**
java.lang.String - The value of the iCalendar VERSION property, for example "2.0".
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### load(InputStream stream) {#load-java.io.InputStream-}
```
public static Appointment load(InputStream stream)
```


Loads an appointment from a stream of iCalendar (ICS) data.

If there are several events, the first one is loaded. Use [CalendarReader](../../com.aspose.email/calendarreader) to read all of them, or set  AppointmentLoadOptions.setEventIndex(\\u2026)  to pick another one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - The appointment read from the stream.
### load(InputStream stream, boolean applyLocalTimeZone) {#load-java.io.InputStream-boolean-}
```
public static Appointment load(InputStream stream, boolean applyLocalTimeZone)
```


Loads an appointment from a stream of iCalendar (ICS) data, optionally converting its times to the local time zone.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |
| applyLocalTimeZone | boolean |  true  to convert the start and end times to the local time zone of the computer. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - The appointment read from the stream.
### load(InputStream stream, AppointmentLoadOptions options) {#load-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-}
```
public static Appointment load(InputStream stream, AppointmentLoadOptions options)
```


Loads an appointment from a stream of iCalendar (ICS) data with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | Options that control loading, or  null  to use the defaults. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - The appointment read from the stream.
### load(String filePath) {#load-java.lang.String-}
```
public static Appointment load(String filePath)
```


Loads an appointment from an iCalendar (ICS) file.

If there are several events, the first one is loaded. Use [CalendarReader](../../com.aspose.email/calendarreader) to read all of them, or set  AppointmentLoadOptions.setEventIndex(\\u2026)  to pick another one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the ICS file. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - The appointment read from the file.
### load(String filePath, AppointmentLoadOptions options) {#load-java.lang.String-com.aspose.email.AppointmentLoadOptions-}
```
public static Appointment load(String filePath, AppointmentLoadOptions options)
```


Loads an appointment from an iCalendar (ICS) file with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the ICS file. |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | Options that control loading, such as which event of the file to read. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - The appointment read from the file.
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


Creates a meeting request for this appointment, with the METHOD set in \#getMethodType().getMethodType() and sequence number 0.

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### requestApointment(int seqId) {#requestApointment-int-}
```
public final AlternateView requestApointment(int seqId)
```


Creates a meeting request for this appointment with the specified sequence number.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| seqId | int | The sequence number to write (the iCalendar SEQUENCE property). |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### requestApointmentByMethodType(int methodType) {#requestApointmentByMethodType-int-}
```
public final AlternateView requestApointmentByMethodType(int methodType)
```


Creates a meeting request for this appointment with the specified iCalendar METHOD.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| methodType | int | The iCalendar METHOD to use, such as  AppointmentMethodType.Request . |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### resetTimeZone() {#resetTimeZone--}
```
public final void resetTimeZone()
```


Sets the start and end time zones of the event to the local time zone of the computer.

Any time zone already defined for the event is discarded. The values of \#getStartDate().getStartDate() and \#getEndDate().getEndDate() are not converted; only the time zone they are read in changes.

### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public final void save(OutputStream stream)
```


Saves the appointment to a stream in iCalendar (ICS) format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |

### save(OutputStream stream, AppointmentSaveOptions saveOptions) {#save-java.io.OutputStream-com.aspose.email.AppointmentSaveOptions-}
```
public final void save(OutputStream stream, AppointmentSaveOptions saveOptions)
```


Saves the appointment to a stream with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |
| saveOptions | [AppointmentSaveOptions](../../com.aspose.email/appointmentsaveoptions) | The save options. Their type, [AppointmentIcsSaveOptions](../../com.aspose.email/appointmenticssaveoptions) or [AppointmentMsgSaveOptions](../../com.aspose.email/appointmentmsgsaveoptions), selects the format. |

### save(OutputStream stream, int saveFormat) {#save-java.io.OutputStream-int-}
```
public final void save(OutputStream stream, int saveFormat)
```


Saves the appointment to a stream in the specified format, with default options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |
| saveFormat | int | The format to save in. |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Saves the appointment to an iCalendar (ICS) file.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |

### save(String filePath, AppointmentSaveOptions saveOptions) {#save-java.lang.String-com.aspose.email.AppointmentSaveOptions-}
```
public final void save(String filePath, AppointmentSaveOptions saveOptions)
```


Saves the appointment to a file with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |
| saveOptions | [AppointmentSaveOptions](../../com.aspose.email/appointmentsaveoptions) | The save options. Their type, [AppointmentIcsSaveOptions](../../com.aspose.email/appointmenticssaveoptions) or [AppointmentMsgSaveOptions](../../com.aspose.email/appointmentmsgsaveoptions), selects the format. |

### save(String filePath, int saveFormat) {#save-java.lang.String-int-}
```
public final void save(String filePath, int saveFormat)
```


Saves the appointment to a file in the specified format, with default options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |
| saveFormat | int | The format to save in. |

### setAppointmentClass(int value) {#setAppointmentClass-int-}
```
public final void setAppointmentClass(int value)
```


Specifies the access classification for the appointment.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setAttendees(MailAddressCollection value) {#setAttendees-com.aspose.email.MailAddressCollection-}
```
public final void setAttendees(MailAddressCollection value)
```


Sets the attendees of the event, except the optional ones, which are in \#getOptionalAttendees().getOptionalAttendees().

The attendees are the recipients of the meeting request produced by \#requestApointment().requestApointment(). The optional participants are kept apart in \#getOptionalAttendees().getOptionalAttendees().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) with the required participants of the event. Each of them is written as an iCalendar ATTENDEE property. |

### setCreatedDate(Date value) {#setCreatedDate-java.util.Date-}
```
public final void setCreatedDate(Date value)
```


Sets the date and time the event was created (the iCalendar CREATED property).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The java.util.Date that represents creation date and time. |

### setDateTimeStamp(Date value) {#setDateTimeStamp-java.util.Date-}
```
public final void setDateTimeStamp(Date value)
```


Sets the date and time the iCalendar object was created (the iCalendar DTSTAMP property).

Together with \#getSequenceId().getSequenceId(), this value tells a recipient which of two messages about the same event is the more recent one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The moment this revision of the event was produced, in UTC. |

### setDescription(String value) {#setDescription-java.lang.String-}
```
public final void setDescription(String value)
```


Sets the plain-text description of the event.

Line breaks are translated between the escaped form used in iCalendar and the line terminator of the current platform, so the text can be used as it is. For a formatted description, set \#getHtmlDescription().getHtmlDescription() as well.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The body text of the event, written to the iCalendar DESCRIPTION property. |

### setEndDate(Date value) {#setEndDate-java.util.Date-}
```
public final void setEndDate(Date value)
```


Sets the end date and time of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The moment the event ends, in the time zone given by \#getEndTimeZone().getEndTimeZone(), written to the iCalendar DTEND property. |

### setEndTimeZone(String value) {#setEndTimeZone-java.lang.String-}
```
public final void setEndTimeZone(String value)
```


Sets the time zone of the end of the event.

Accepts an IANA time zone name, such as  America/New\_York , or a Windows time zone ID, such as  Eastern Standard Time . Whichever form is assigned, the identifier is normalized, so the value read back may differ from the one that was set.

Use \#setTimeZone(String).setTimeZone(String) to set the start and the end time zone at once, or \#resetTimeZone().resetTimeZone() to set both to the time zone of the computer.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The identifier of the time zone \#getEndDate().getEndDate() is expressed in, or  null  when the event carries no time zone. |

### setFlags(int value) {#setFlags-int-}
```
public final void setFlags(int value)
```


Sets the flags of the event, such as whether it lasts all day.

This example marks the event as an all-day one.

```

 appointment.setFlags(AppointmentFlags.AllDayEvent);
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A combination of [AppointmentFlags](../../com.aspose.email/appointmentflags) values; the default is  AppointmentFlags.None . |

### setHtmlDescription(String value) {#setHtmlDescription-java.lang.String-}
```
public final void setHtmlDescription(String value)
```


Sets the HTML version of the description.

When this property is set, \#getAppointmentHtml().getAppointmentHtml() returns it unchanged instead of building the details from the other properties. Set \#getDescription().getDescription() as well, so that applications which cannot display HTML still show the text.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The body text of the event as HTML markup. |

### setLastModifiedDate(Date value) {#setLastModifiedDate-java.util.Date-}
```
public final void setLastModifiedDate(Date value)
```


Sets the date and time the event was last modified (the iCalendar LAST-MODIFIED property).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The java.util.Date that represents modification date and time. |

### setLocation(String value) {#setLocation-java.lang.String-}
```
public final void setLocation(String value)
```


Sets the location of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The place where the event is held, for example a room name or an address, written to the iCalendar LOCATION property. |

### setMethodType(int value) {#setMethodType-int-}
```
public final void setMethodType(int value)
```


Sets the iCalendar METHOD of the event, such as a request or a cancellation. The default for a new appointment is  AppointmentMethodType.Request .

A method set in [AppointmentIcsSaveOptions.getMethodType()](../../com.aspose.email/appointmenticssaveoptions\#getMethodType--) takes precedence over this value when the event is saved.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | An [AppointmentMethodType](../../com.aspose.email/appointmentmethodtype) value that says what the event is for. |

### setMicrosoftBusyStatus(int value) {#setMicrosoftBusyStatus-int-}
```
public final void setMicrosoftBusyStatus(int value)
```


Sets how the time of the event is shown in the calendar of the organizer, such as busy or free (the X-MICROSOFT-CDO-BUSYSTATUS property).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | An [MSBusyStatus](../../com.aspose.email/msbusystatus) value; the default for a new appointment is  MSBusyStatus.NotDefined . |

### setMicrosoftImportance(int value) {#setMicrosoftImportance-int-}
```
public final void setMicrosoftImportance(int value)
```


Sets the importance of the event (the X-MICROSOFT-CDO-IMPORTANCE property).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | An [MSImportance](../../com.aspose.email/msimportance) value; the default for a new appointment is  MSImportance.NotDefined . |

### setMicrosoftIntendedStatus(int value) {#setMicrosoftIntendedStatus-int-}
```
public final void setMicrosoftIntendedStatus(int value)
```


Sets how the organizer wants attendees to show the time of the meeting, such as busy or free (the X-MICROSOFT-CDO-INTENDEDSTATUS property).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | An [MSIntendedStatus](../../com.aspose.email/msintendedstatus) value; the default for a new appointment is  MSIntendedStatus.NotDefined . |

### setOrganizer(MailAddress value) {#setOrganizer-com.aspose.email.MailAddress-}
```
public final void setOrganizer(MailAddress value)
```


Sets the organizer of the event.

The organizer receives the replies of the attendees and is the only participant allowed to send updates or cancellations for the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) | The [MailAddress](../../com.aspose.email/mailaddress) of the user who owns the event, written to the iCalendar ORGANIZER property. |

### setProductId(String value) {#setProductId-java.lang.String-}
```
public final void setProductId(String value)
```


Sets the identifier of the product that created the event (the iCalendar PRODID property).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | A string that names the application which produced the calendar, for example "-//Aspose Ltd//iCalendar Builder//EN". |

### setRecurrence(RecurrencePattern value) {#setRecurrence-com.aspose.email.RecurrencePattern-}
```
public final void setRecurrence(RecurrencePattern value)
```


Sets the recurrence pattern of the event, or  null  if it does not repeat.

\#getStartDate().getStartDate() and \#getEndDate().getEndDate() define the first occurrence of the series; the pattern defines the ones that follow.

This example makes the event repeat every week for ten weeks.

```

 // Repeat once a week, ten times in all
 appointment.setRecurrence(new WeeklyRecurrencePattern(10, 1));
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [RecurrencePattern](../../com.aspose.email/recurrencepattern) | A [RecurrencePattern](../../com.aspose.email/recurrencepattern) that describes how the event repeats, or  null  for a single occurrence. |

### setStartDate(Date value) {#setStartDate-java.util.Date-}
```
public final void setStartDate(Date value)
```


Sets the start date and time of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The moment the event begins, in the time zone given by \#getStartTimeZone().getStartTimeZone(), written to the iCalendar DTSTART property. |

### setStartTimeZone(String value) {#setStartTimeZone-java.lang.String-}
```
public final void setStartTimeZone(String value)
```


Sets the time zone of the start of the event.

Accepts an IANA time zone name, such as  America/New\_York , or a Windows time zone ID, such as  Eastern Standard Time . Whichever form is assigned, the identifier is normalized, so the value read back may differ from the one that was set.

Use \#setTimeZone(String).setTimeZone(String) to set the start and the end time zone at once, or \#resetTimeZone().resetTimeZone() to set both to the time zone of the computer.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The identifier of the time zone \#getStartDate().getStartDate() is expressed in, or  null  when the event carries no time zone. |

### setStatus(int value) {#setStatus-int-}
```
public final void setStatus(int value)
```


Sets the status of the event, such as tentative or confirmed (the iCalendar STATUS property). The default for a new appointment is  AppointmentStatus.Tentative .

\#cancelAppointment().cancelAppointment() sets the status to  AppointmentStatus.Cancelled  in the cancellation it produces, so there is no need to set it by hand when calling off a meeting.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | An [AppointmentStatus](../../com.aspose.email/appointmentstatus) value describing the state of the event itself. |

### setSummary(String value) {#setSummary-java.lang.String-}
```
public final void setSummary(String value)
```


Sets the summary (subject) of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | A short title for the event, which calendar applications show in the day view and use as the subject of a meeting request. It is written to the iCalendar SUMMARY property. |

### setTimeZone(String tzName) {#setTimeZone-java.lang.String-}
```
public final void setTimeZone(String tzName)
```


Sets both the start and the end time zone of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| tzName | java.lang.String | An IANA time zone name, such as  America/New\_York , or a Windows time zone ID, such as  Eastern Standard Time . |

### setTransparency(int value) {#setTransparency-int-}
```
public final void setTransparency(int value)
```


Sets whether the event blocks time in free/busy searches (the iCalendar TRANSP property). The default for a new appointment is  AppointmentTransparency.Opaque .

This is the standard iCalendar way of showing availability. Microsoft Outlook and Exchange use \#getMicrosoftBusyStatus().getMicrosoftBusyStatus() instead, which distinguishes further states such as tentative and out of office.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  AppointmentTransparency.Opaque  to take up the time, or  AppointmentTransparency.Transparent  to leave it available. |

### setUniqueId(String value) {#setUniqueId-java.lang.String-}
```
public final void setUniqueId(String value)
```


Sets the unique identifier of the event (the iCalendar UID property). In Microsoft Exchange it corresponds to the PidLidGlobalObjectId MAPI property.

All copies of the same event share this identifier, which is how an update or a cancellation is matched to the event it refers to. Keep it unchanged when resending an event, and give a new event an identifier of its own.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | A globally unique identifier of the event. |

### toMailMessage() {#toMailMessage--}
```
public final MailMessage toMailMessage()
```


Creates an email message that carries this appointment as a meeting request.

The METHOD is taken from \#getMethodType().getMethodType(), or is REQUEST when that is  AppointmentMethodType.None ; the sequence number is 0.

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) that carries the event as a text/calendar alternate view.
### toMailMessage(int action) {#toMailMessage-int-}
```
public final MailMessage toMailMessage(int action)
```


Creates an email message that carries this appointment as a meeting request, update or cancellation.

The sequence number is 0 for a request, 1 for an update and 2 for a cancellation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| action | int | Whether the message requests, updates or cancels the meeting (an [AppointmentAction](../../com.aspose.email/appointmentaction) value). |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) that carries the event as a text/calendar alternate view.
### toMailMessage(int action, int seqId) {#toMailMessage-int-int-}
```
public final MailMessage toMailMessage(int action, int seqId)
```


Creates an email message that carries this appointment as a meeting request, update or cancellation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| action | int | Whether the message requests, updates or cancels the meeting (an [AppointmentAction](../../com.aspose.email/appointmentaction) value). |
| seqId | int | The sequence number (the iCalendar SEQUENCE property): the revision of the event within a sequence of updates. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) that carries the event as a text/calendar alternate view.
### toMapiMessage() {#toMapiMessage--}
```
public final MapiMessage toMapiMessage()
```


Converts the appointment to an Outlook message, which can then be saved as an .msg file.

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A [MapiMessage](../../com.aspose.email/mapimessage) that represents the appointment.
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


Creates an update of this meeting to send to its attendees.

The update gets sequence number 1. Use the overload with a sequence number to set it explicitly.

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### updateAppointment(int seqId) {#updateAppointment-int-}
```
public final AlternateView updateAppointment(int seqId)
```


Creates an update of this meeting with the specified sequence number.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| seqId | int | The sequence number to write (the iCalendar SEQUENCE property). |

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

