---
title: Appointment.HtmlDescription
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets the HTML version of the description
type: docs
weight: 120
url: /net/aspose.email.calendar/appointment/htmldescription/
---
## Appointment.HtmlDescription property

Gets or sets the HTML version of the description.

```csharp
public string HtmlDescription { get; set; }
```

### Property Value

The body text of the event as HTML markup.

## Remarks

When this property is set, [`GetAppointmentHtml`](../getappointmenthtml/) returns it unchanged instead of building the details from the other properties. Set [`Description`](../description/) as well, so that applications which cannot display HTML still show the text.

### See Also

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


