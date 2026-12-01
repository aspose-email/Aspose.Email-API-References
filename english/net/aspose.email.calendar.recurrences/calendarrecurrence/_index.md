---
title: Class CalendarRecurrence
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.CalendarRecurrence class. Represents a complete iCalendar recurrence the rules and the individual dates that together define when a series of events takes place
type: docs
weight: 670
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/
---
## CalendarRecurrence class

Represents a complete iCalendar recurrence: the rules and the individual dates that together define when a series of events takes place.

```csharp
public class CalendarRecurrence : IEquatable<CalendarRecurrence>
```

## Constructors

| Name | Description |
| --- | --- |
| [CalendarRecurrence](calendarrecurrence/#constructor)() | Initializes a new, empty instance of the `CalendarRecurrence` class. |
| [CalendarRecurrence](calendarrecurrence/#constructor_1)(string) | Initializes a new instance of the `CalendarRecurrence` class from an iCalendar recurrence pattern. |

## Properties

| Name | Description |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/calendarrecurrence/enddate/) { get; set; } | Gets or sets the date the first occurrence ends on. |
| [ExDates](../../aspose.email.calendar.recurrences/calendarrecurrence/exdates/) { get; } | Gets the single dates left out of the series (the iCalendar EXDATE parts). |
| [ExRules](../../aspose.email.calendar.recurrences/calendarrecurrence/exrules/) { get; } | Gets the rules that take occurrences out of the series (the iCalendar EXRULE parts). |
| [RDates](../../aspose.email.calendar.recurrences/calendarrecurrence/rdates/) { get; } | Gets the single dates added to the series (the iCalendar RDATE parts). |
| [RRules](../../aspose.email.calendar.recurrences/calendarrecurrence/rrules/) { get; } | Gets the rules that generate the occurrences of the series (the iCalendar RRULE parts). |
| [StartDate](../../aspose.email.calendar.recurrences/calendarrecurrence/startdate/) { get; set; } | Gets or sets the date the series starts from. |

## Methods

| Name | Description |
| --- | --- |
| static [FromiCalendar](../../aspose.email.calendar.recurrences/calendarrecurrence/fromicalendar/)(string) | Creates a recurrence from an iCalendar recurrence pattern. |
| static [FromRecurrence](../../aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/#fromrecurrence)(string) | Creates a recurrence from the XML recurrence pattern used by Microsoft Exchange Web Services. |
| static [FromRecurrence](../../aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/#fromrecurrence_1)(XmlElement) | Creates a recurrence from an XmlElement that holds the XML recurrence pattern used by Microsoft Exchange Web Services. |
| virtual [Equals](../../aspose.email.calendar.recurrences/calendarrecurrence/equals/#equals)(CalendarRecurrence) | Determines whether the specified `CalendarRecurrence` is equal to this instance. |
| override [Equals](../../aspose.email.calendar.recurrences/calendarrecurrence/equals/#equals_1)(object) | Determines whether the specified object is equal to the current object. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences)() | Generates every occurrence of the series, from its start date onwards. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_1)(int) | Generates the first occurrences of the series, at most the requested number of them. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_2)(DateTime, DateTime) | Generates the occurrences of the series that fall within the specified range of dates. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_3)(DateTime, DateTime, int) | Generates the occurrences of the series that fall within the specified range of dates, at most the requested number of them. |
| override [GetHashCode](../../aspose.email.calendar.recurrences/calendarrecurrence/gethashcode/)() | Returns a hash code for this instance. |
| [ToiCalendar](../../aspose.email.calendar.recurrences/calendarrecurrence/toicalendar/)() | Returns the recurrence as iCalendar text. |
| [operator ==](../../aspose.email.calendar.recurrences/calendarrecurrence/op_equality/) | Determines whether two recurrences are equal. |
| [operator !=](../../aspose.email.calendar.recurrences/calendarrecurrence/op_inequality/) | Determines whether two recurrences are not equal. |

## Remarks

A recurrence is made of four parts, each of which may hold several entries:

* [`RRules`](./rrules/) — the rules that generate the occurrences (the iCalendar RRULE parts).
* [`ExRules`](./exrules/) — the rules that take occurrences out again (EXRULE).
* [`RDates`](./rdates/) — single dates added to the series (RDATE).
* [`ExDates`](./exdates/) — single dates left out of the series (EXDATE).

[`StartDate`](./startdate/) is the date the series starts from and must be set before any occurrence can be worked out. Call one of the `GenerateOccurrences` overloads to get the dates the series falls on, and [`ToiCalendar`](./toicalendar/) to write the recurrence back as iCalendar text.

This class models a recurrence in full, which makes it more capable, and more verbose, than the [`RecurrencePattern`](../recurrencepattern/) family used by [`Recurrence`](../../aspose.email.calendar/appointment/recurrence/).

## Examples

This example lists the first five occurrences of an event held every second Tuesday.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
recurrence.StartDate = new DateTime(2026, 11, 3);

var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Weekly;
rule.Interval = 2;
rule.ByDay.Add(DayOfWeek.Tuesday);

foreach (DateTime date in recurrence.GenerateOccurrences(5))
{
    Console.WriteLine(date.ToShortDateString());
}
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


