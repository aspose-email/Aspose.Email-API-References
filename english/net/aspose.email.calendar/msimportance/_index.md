---
title: Enum MSImportance
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.MSImportance enum. Defines the importance of an event as used by Microsoft Outlook and Exchange the XMICROSOFTCDOIMPORTANCE property
type: docs
weight: 600
url: /net/aspose.email.calendar/msimportance/
---
## MSImportance enumeration

Defines the importance of an event, as used by Microsoft Outlook and Exchange (the X-MICROSOFT-CDO-IMPORTANCE property).

```csharp
public enum MSImportance
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NotDefined | `-1` | The importance is not set. The X-MICROSOFT-CDO-IMPORTANCE property is not written. |
| Low | `0` | Low importance. Outlook marks the item with a low-priority arrow. |
| Normal | `1` | Normal importance. This is the usual value for an event and is shown without a priority marker. |
| High | `2` | High importance. Outlook marks the item with a high-priority exclamation mark. |

## Remarks

The importance is shown in Outlook as a high-priority or low-priority marker on the item. It does not affect the scheduling of the event in any way.

This value is written only to formats that support the Microsoft calendar extensions, such as ICS files produced for Outlook and Exchange, and MSG files.

## Examples

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftImportance = MSImportance.High;
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


