---
title: CalendarRecurrence.FromRecurrence
second_title: Aspose.Email for .NET API Reference
description: CalendarRecurrence method. Creates a recurrence from the XML recurrence pattern used by Microsoft Exchange Web Services
type: docs
weight: 30
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/
---
## FromRecurrence(string) {#fromrecurrence}

Creates a recurrence from the XML recurrence pattern used by Microsoft Exchange Web Services.

```csharp
public static CalendarRecurrence FromRecurrence(string xmlString)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xmlString | String | The XML text of the pattern. |

### Return Value

The [`CalendarRecurrence`](../) the XML describes.

### Exceptions

| exception | condition |
| --- | --- |
| XmlException | *xmlString* is not well-formed XML. |

### See Also

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## FromRecurrence(XmlElement) {#fromrecurrence_1}

Creates a recurrence from an XmlElement that holds the XML recurrence pattern used by Microsoft Exchange Web Services.

```csharp
public static CalendarRecurrence FromRecurrence(XmlElement xmlElement)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xmlElement | XmlElement | The element that holds the pattern. |

### Return Value

The [`CalendarRecurrence`](../) the element describes.

## Remarks

Use this overload when the pattern is already part of a larger XML document that has been parsed.

### See Also

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


