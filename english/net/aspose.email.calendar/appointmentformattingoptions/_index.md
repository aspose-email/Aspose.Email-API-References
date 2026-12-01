---
title: Class AppointmentFormattingOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentFormattingOptions class. Templates that GetAppointmentText uses to render the details of an appointment as plain text or HTML
type: docs
weight: 460
url: /net/aspose.email.calendar/appointmentformattingoptions/
---
## AppointmentFormattingOptions class

Templates that [`GetAppointmentText`](../appointment/getappointmenttext/) uses to render the details of an appointment as plain text or HTML.

```csharp
public class AppointmentFormattingOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [AppointmentFormattingOptions](appointmentformattingoptions/)() | Initializes a new instance of the `AppointmentFormattingOptions` class with the plain-text templates. |

## Properties

| Name | Description |
| --- | --- |
| [CssStyles](../../aspose.email.calendar/appointmentformattingoptions/cssstyles/) { get; set; } | Gets or sets markup to add to the head of the HTML output, typically a `<style>` element. |
| [DescriptionFormat](../../aspose.email.calendar/appointmentformattingoptions/descriptionformat/) { get; set; } | Gets or sets the template for the description. |
| [EndDateFormat](../../aspose.email.calendar/appointmentformattingoptions/enddateformat/) { get; set; } | Gets or sets the template for the end date and time. |
| [IsTextFormat](../../aspose.email.calendar/appointmentformattingoptions/istextformat/) { get; } | Gets a value indicating whether the templates produce plain text rather than HTML. |
| [LocationFormat](../../aspose.email.calendar/appointmentformattingoptions/locationformat/) { get; set; } | Gets or sets the template for the location. |
| [OrganizerFormat](../../aspose.email.calendar/appointmentformattingoptions/organizerformat/) { get; set; } | Gets or sets the template for the organizer. |
| [StartDateFormat](../../aspose.email.calendar/appointmentformattingoptions/startdateformat/) { get; set; } | Gets or sets the template for the start date and time. |
| [TimezoneFormat](../../aspose.email.calendar/appointmentformattingoptions/timezoneformat/) { get; set; } | Gets or sets the template for the time zone. |
| [TitleFormat](../../aspose.email.calendar/appointmentformattingoptions/titleformat/) { get; set; } | Gets or sets the template for the title (the summary of the appointment). |

## Methods

| Name | Description |
| --- | --- |
| static [CreateAsHtml](../../aspose.email.calendar/appointmentformattingoptions/createashtml/)() | Creates formatting options with the HTML templates. |

## Remarks

This class provides a flexible way to customize how appointment information is formatted when converted to text or HTML. Each template is a composite format string that can be customized to include specific fields and formatting.

Templates use index placeholders like `{0}` which are replaced with actual values such as the location, summary, or dates. The default templates are optimized for readability in their respective formats.

Use [`CreateAsHtml`](./createashtml/) to create an instance with HTML formatting, or use the default constructor for plain text formatting.

## Examples

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Use HTML formatting
var htmlOptions = AppointmentFormattingOptions.CreateAsHtml();
string htmlText = appointment.GetAppointmentText(htmlOptions);

// Customize a template
var textOptions = new AppointmentFormattingOptions();
textOptions.TitleFormat = "=== {0} ===";
textOptions.LocationFormat = "Where: {0}";
string text = appointment.GetAppointmentText(textOptions);
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


