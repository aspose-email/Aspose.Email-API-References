---
title: AppointmentIcsSaveOptions.CreateNew
second_title: Aspose.Email for .NET API Reference
description: AppointmentIcsSaveOptions property. Gets or sets whether to create a new calendar true the default or to add the event to the end of an existing one false
type: docs
weight: 40
url: /net/aspose.email.calendar/appointmenticssaveoptions/createnew/
---
## AppointmentIcsSaveOptions.CreateNew property

Gets or sets whether to create a new calendar (`true`, the default) or to add the event to the end of an existing one (`false`).

```csharp
public bool CreateNew { get; set; }
```

### Property Value

`true` to write a complete calendar that replaces the contents of the target; `false` to append the event to a calendar that is already there.

## Examples

This example writes two events into a single ICS file.

[C#]

```csharp
first.Save("calendar.ics", new AppointmentIcsSaveOptions { CreateNew = true });
second.Save("calendar.ics", new AppointmentIcsSaveOptions { CreateNew = false });
```

### See Also

* class [AppointmentIcsSaveOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmenticssaveoptions/)
* assembly [Aspose.Email](../../../)


