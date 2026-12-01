---
title: Class AppointmentIcsSaveOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentIcsSaveOptions class. Represents options for saving an appointment or meeting to an ICS iCalendar file
type: docs
weight: 470
url: /net/aspose.email.calendar/appointmenticssaveoptions/
---
## AppointmentIcsSaveOptions class

Represents options for saving an appointment or meeting to an ICS (iCalendar) file.

```csharp
public sealed class AppointmentIcsSaveOptions : AppointmentSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [AppointmentIcsSaveOptions](appointmenticssaveoptions/#constructor)() | Initializes a new instance of the `AppointmentIcsSaveOptions` class with the default settings. |
| [AppointmentIcsSaveOptions](appointmenticssaveoptions/#constructor_1)(AppointmentAction) | Initializes a new instance of the `AppointmentIcsSaveOptions` class for the specified action. |

## Properties

| Name | Description |
| --- | --- |
| static [Default](../../aspose.email.calendar/appointmenticssaveoptions/default/) { get; } | Gets a new instance of the default iCalendar save options, with `Action` set to `AppointmentAction.Create`. |
| [Action](../../aspose.email.calendar/appointmenticssaveoptions/action/) { get; set; } | Gets or sets whether the event is saved as new, as an update or as a cancellation. The default is `AppointmentAction.Create`. |
| [CreateNew](../../aspose.email.calendar/appointmenticssaveoptions/createnew/) { get; set; } | Gets or sets whether to create a new calendar (`true`, the default) or to add the event to the end of an existing one (`false`). |
| [EndTimeZone](../../aspose.email.calendar/appointmenticssaveoptions/endtimezone/) { get; set; } | Gets or sets the time zone for the end of the event. When set, it is assigned to the `EndTimeZone` of each appointment written. |
| [MethodType](../../aspose.email.calendar/appointmenticssaveoptions/methodtype/) { get; set; } | Gets or sets the iCalendar METHOD to write. `AppointmentMethodType.None`, the default, keeps the `MethodType` of the appointment. |
| [ProductId](../../aspose.email.calendar/appointmenticssaveoptions/productid/) { get; set; } | Gets or sets the identifier of the product that creates the calendar (the iCalendar PRODID property). |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | Gets the format to which the appointment will be saved. |
| [SequenceId](../../aspose.email.calendar/appointmenticssaveoptions/sequenceid/) { get; set; } | Gets or sets the sequence number to write (the iCalendar SEQUENCE property). A negative value, the default, keeps the `SequenceId` of the appointment. |
| [StartTimeZone](../../aspose.email.calendar/appointmenticssaveoptions/starttimezone/) { get; set; } | Gets or sets the time zone for the start of the event. When set, it is assigned to the `StartTimeZone` of each appointment written. |

## Remarks

The `AppointmentIcsSaveOptions` class allows specifying various settings for controlling how appointments or meetings are saved to an iCalendar file. These options include setting the creation mode, specifying the method type, product identifier, and action to be taken when saving the file.

Use [`CreateNew`](./createnew/) to choose between writing a new calendar and appending an event to an existing one, which makes it possible to build a calendar that holds several events.

To save an appointment as an Outlook message instead, use [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/).

## Examples

This example demonstrates how to create and save a meeting to an ICS file using `AppointmentIcsSaveOptions`.

[C#]

```csharp
// Create a new appointment for a meeting
var meeting = new Appointment(
    "Meeting Room 3 at Office Headquarters",  // Location
    "Monthly Meeting",                        // Summary
    "Please confirm your availability.",      // Description
    new DateTime(2015, 2, 8, 13, 0, 0),       // Start date
    new DateTime(2015, 2, 8, 14, 0, 0),       // End date
    "from@domain.com",                        // Organizer
    "attendees@domain.com");                  // Attendees

// Set the save options for ICS file
var saveOptions = new AppointmentIcsSaveOptions
{
    CreateNew = true,
    MethodType = AppointmentMethodType.Request,
    ProductId = "Aspose.Email",
    Action = AppointmentAction.Create
};

// Save the meeting to an ICS file
meeting.Save("meeting.ics", saveOptions);
```

[Visual Basic]

```csharp
' Create a new appointment for a meeting
Dim meeting As New Appointment(
    "Meeting Room 3 at Office Headquarters",  ' Location
    "Monthly Meeting",                        ' Summary
    "Please confirm your availability.",      ' Description
    New DateTime(2015, 2, 8, 13, 0, 0),       ' Start date
    New DateTime(2015, 2, 8, 14, 0, 0),       ' End date
    "from@domain.com",                        ' Organizer
    "attendees@domain.com")                   ' Attendees

' Set the save options for ICS file
Dim saveOptions As New AppointmentIcsSaveOptions With {
    .CreateNew = True,
    .MethodType = AppointmentMethodType.Request,
    .ProductId = "Aspose.Email",
    .Action = AppointmentAction.Create
}

' Save the meeting to an ICS file
meeting.Save("meeting.ics", saveOptions)
```

### See Also

* class [AppointmentSaveOptions](../appointmentsaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


