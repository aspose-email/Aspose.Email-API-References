---
title: CalendarRecurrence
second_title: Aspose.Email for Java API Reference
description: Represents a complete iCalendar recurrence the rules and the individual dates that together define when a series of events takes place.
type: docs
weight: 99
url: /java/com.aspose.email/calendarrecurrence/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class CalendarRecurrence implements System.IEquatable<CalendarRecurrence>
```

Represents a complete iCalendar recurrence: the rules and the individual dates that together define when a series of events takes place.

A recurrence is made of four parts, each of which may hold several entries:

 *  \#getRRules().getRRules() \\u2014 the rules that generate the occurrences (the iCalendar RRULE parts).
 *  \#getExRules().getExRules() \\u2014 the rules that take occurrences out again (EXRULE).
 *  \#getRDates().getRDates() \\u2014 single dates added to the series (RDATE).
 *  \#getExDates().getExDates() \\u2014 single dates left out of the series (EXDATE).

\#getStartDate().getStartDate() is the date the series starts from and must be set before any occurrence can be worked out. Call one of the  generateOccurrences  overloads to get the dates the series falls on, and \#toiCalendar().toiCalendar() to write the recurrence back as iCalendar text.

This class models a recurrence in full, which makes it more capable, and more verbose, than the [RecurrencePattern](../../com.aspose.email/recurrencepattern) family used by [Appointment.getRecurrence()](../../com.aspose.email/appointment\#getRecurrence--).

This example lists the first five occurrences of an event held every second Tuesday.

```

 CalendarRecurrence recurrence = new CalendarRecurrence();
 recurrence.setStartDate(new java.util.GregorianCalendar(2026, java.util.Calendar.NOVEMBER, 3).getTime());

 RecurrenceRule rule = recurrence.getRRules().add();
 rule.setFrequency(Frequency.Weekly);
 rule.setInterval(2);
 rule.getByDay().add(DayOfWeek.Tuesday);

 DateCollection dates = recurrence.generateOccurrences(5);
 for (int i = 0; i < dates.size(); i++) {
     java.util.Date date = dates.getItem(i);
     System.out.println(java.text.DateFormat.getDateInstance(java.text.DateFormat.SHORT).format(date));
 }
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [CalendarRecurrence()](#CalendarRecurrence--) | Initializes a new, empty instance of the [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) class. |
| [CalendarRecurrence(String pattern)](#CalendarRecurrence-java.lang.String-) | Initializes a new instance of the [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) class from an iCalendar recurrence pattern. |
## Methods

| Method | Description |
| --- | --- |
| [equals(CalendarRecurrence other)](#equals-com.aspose.email.CalendarRecurrence-) | Determines whether the specified [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) is equal to this instance. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [fromRecurrence(String xmlString)](#fromRecurrence-java.lang.String-) | Creates a recurrence from the XML recurrence pattern used by Microsoft Exchange Web Services. |
| [fromiCalendar(String pattern)](#fromiCalendar-java.lang.String-) | Creates a recurrence from an iCalendar recurrence pattern. |
| [generateOccurrences()](#generateOccurrences--) | Generates every occurrence of the series, from its start date onwards. |
| [generateOccurrences(int nNextOccurrences)](#generateOccurrences-int-) | Generates the first occurrences of the series, at most the requested number of them. |
| [generateOccurrences(Date rangeStart, Date rangeEnd)](#generateOccurrences-java.util.Date-java.util.Date-) | Generates the occurrences of the series that fall within the specified range of dates. |
| [generateOccurrences(Date rangeStart, Date rangeEnd, int nNextOccurrences)](#generateOccurrences-java.util.Date-java.util.Date-int-) | Generates the occurrences of the series that fall within the specified range of dates, at most the requested number of them. |
| [getClass()](#getClass--) |  |
| [getEndDate()](#getEndDate--) | Gets the date the first occurrence ends on. |
| [getExDates()](#getExDates--) | Gets the single dates left out of the series (the iCalendar EXDATE parts). |
| [getExRules()](#getExRules--) | Gets the rules that take occurrences out of the series (the iCalendar EXRULE parts). |
| [getRDates()](#getRDates--) | Gets the single dates added to the series (the iCalendar RDATE parts). |
| [getRRules()](#getRRules--) | Gets the rules that generate the occurrences of the series (the iCalendar RRULE parts). |
| [getStartDate()](#getStartDate--) | Gets the date the series starts from. |
| [hashCode()](#hashCode--) | Returns a hash code for this instance. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(CalendarRecurrence left, CalendarRecurrence right)](#op-Equality-com.aspose.email.CalendarRecurrence-com.aspose.email.CalendarRecurrence-) | Determines whether two recurrences are equal. |
| [op_Inequality(CalendarRecurrence left, CalendarRecurrence right)](#op-Inequality-com.aspose.email.CalendarRecurrence-com.aspose.email.CalendarRecurrence-) | Determines whether two recurrences are not equal. |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | Sets the date the first occurrence ends on. |
| [setStartDate(Date value)](#setStartDate-java.util.Date-) | Sets the date the series starts from. |
| [toString()](#toString--) |  |
| [toiCalendar()](#toiCalendar--) | Returns the recurrence as iCalendar text. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CalendarRecurrence() {#CalendarRecurrence--}
```
public CalendarRecurrence()
```


Initializes a new, empty instance of the [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) class.

Set \#getStartDate().getStartDate() and add at least one rule to \#getRRules().getRRules() before generating occurrences.

### CalendarRecurrence(String pattern) {#CalendarRecurrence-java.lang.String-}
```
public CalendarRecurrence(String pattern)
```


Initializes a new instance of the [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) class from an iCalendar recurrence pattern.

```

 CalendarRecurrence recurrence = new CalendarRecurrence(
         "DTSTART:20261103T090000Z\r\nRRULE:FREQ=WEEKLY;INTERVAL=2;BYDAY=TU");
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| pattern | java.lang.String | The iCalendar text to parse, which may hold DTSTART, RRULE, EXRULE, RDATE and EXDATE lines. |

### equals(CalendarRecurrence other) {#equals-com.aspose.email.CalendarRecurrence-}
```
public boolean equals(CalendarRecurrence other)
```


Determines whether the specified [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) is equal to this instance.

The rules and the dates are compared as sets, so the order they were added in does not matter.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) | The [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) to compare with this instance. |

**Returns:**
boolean -  true  if both recurrences have the same start date and the same rules and dates; otherwise,  false .
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determines whether the specified object is equal to the current object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | The object to compare with the current object. |

**Returns:**
boolean -  true  if  obj  is a [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) equal to this instance; otherwise,  false .
### fromRecurrence(String xmlString) {#fromRecurrence-java.lang.String-}
```
public static CalendarRecurrence fromRecurrence(String xmlString)
```


Creates a recurrence from the XML recurrence pattern used by Microsoft Exchange Web Services.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| xmlString | java.lang.String | The XML text of the pattern. |

**Returns:**
[CalendarRecurrence](../../com.aspose.email/calendarrecurrence) - The [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) the XML describes.
### fromiCalendar(String pattern) {#fromiCalendar-java.lang.String-}
```
public static CalendarRecurrence fromiCalendar(String pattern)
```


Creates a recurrence from an iCalendar recurrence pattern.

This method does the same as \#CalendarRecurrence(String).CalendarRecurrence(String) and reads better where a recurrence is built in one expression.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| pattern | java.lang.String | The iCalendar text to parse, which may hold DTSTART, RRULE, EXRULE, RDATE and EXDATE lines. |

**Returns:**
[CalendarRecurrence](../../com.aspose.email/calendarrecurrence) - The [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) the text describes.
### generateOccurrences() {#generateOccurrences--}
```
public final DateCollection generateOccurrences()
```


Generates every occurrence of the series, from its start date onwards.

A series that never ends would produce an unbounded number of dates, so generation stops at the end of the year 9000. Use \#generateOccurrences(int).generateOccurrences(int) or \#generateOccurrences(Date, Date).generateOccurrences(Date, Date) to ask for a smaller set.

**Returns:**
[DateCollection](../../com.aspose.email/datecollection) - A [DateCollection](../../com.aspose.email/datecollection) with the dates the series falls on, in ascending order.
### generateOccurrences(int nNextOccurrences) {#generateOccurrences-int-}
```
public final DateCollection generateOccurrences(int nNextOccurrences)
```


Generates the first occurrences of the series, at most the requested number of them.

Use this overload for a series that never ends, where generating every occurrence is not possible.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| nNextOccurrences | int | The number of occurrences to generate. |

**Returns:**
[DateCollection](../../com.aspose.email/datecollection) - A [DateCollection](../../com.aspose.email/datecollection) with up to  nNextOccurrences  dates, in ascending order. Fewer are returned when the series ends first.
### generateOccurrences(Date rangeStart, Date rangeEnd) {#generateOccurrences-java.util.Date-java.util.Date-}
```
public final DateCollection generateOccurrences(Date rangeStart, Date rangeEnd)
```


Generates the occurrences of the series that fall within the specified range of dates.

Use this overload to fill a calendar view, by asking only for the occurrences of the period on screen.

```

 DateCollection dates = recurrence.generateOccurrences(
         new java.util.GregorianCalendar(2026, java.util.Calendar.NOVEMBER, 1).getTime(),
         new java.util.GregorianCalendar(2026, java.util.Calendar.NOVEMBER, 30).getTime());
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| rangeStart | java.util.Date | The first date to consider. |
| rangeEnd | java.util.Date | The last date to consider. |

**Returns:**
[DateCollection](../../com.aspose.email/datecollection) - A [DateCollection](../../com.aspose.email/datecollection) with the dates within the range, in ascending order.
### generateOccurrences(Date rangeStart, Date rangeEnd, int nNextOccurrences) {#generateOccurrences-java.util.Date-java.util.Date-int-}
```
public final DateCollection generateOccurrences(Date rangeStart, Date rangeEnd, int nNextOccurrences)
```


Generates the occurrences of the series that fall within the specified range of dates, at most the requested number of them.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| rangeStart | java.util.Date | The first date to consider. |
| rangeEnd | java.util.Date | The last date to consider. |
| nNextOccurrences | int | The number of occurrences to generate. |

**Returns:**
[DateCollection](../../com.aspose.email/datecollection) - A [DateCollection](../../com.aspose.email/datecollection) with up to  nNextOccurrences  dates from within the range, in ascending order.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEndDate() {#getEndDate--}
```
public final Date getEndDate()
```


Gets the date the first occurrence ends on.

This is the end of a single occurrence, not of the series. The end of the series is set on the rule itself, through [RecurrenceRule.getUntil()](../../com.aspose.email/recurrencerule\#getUntil--) or [RecurrenceRule.getCount()](../../com.aspose.email/recurrencerule\#getCount--).

**Returns:**
java.util.Date - The date and time the first occurrence ends, written to the iCalendar DTEND property.
### getExDates() {#getExDates--}
```
public final DateCollection getExDates()
```


Gets the single dates left out of the series (the iCalendar EXDATE parts).

Use this collection to drop individual occurrences, for instance a weekly meeting that does not take place over a public holiday.

**Returns:**
[DateCollection](../../com.aspose.email/datecollection) - A [DateCollection](../../com.aspose.email/datecollection), which is empty for a new recurrence.
### getExRules() {#getExRules--}
```
public final RecurrenceRuleCollection getExRules()
```


Gets the rules that take occurrences out of the series (the iCalendar EXRULE parts).

An exception rule removes the dates it generates from those produced by \#getRRules().getRRules(), which is how a pattern such as "every day except the first of the month" is expressed. EXRULE is deprecated in RFC 5545, so prefer \#getExDates().getExDates() where the dates are known.

**Returns:**
[RecurrenceRuleCollection](../../com.aspose.email/recurrencerulecollection) - A [RecurrenceRuleCollection](../../com.aspose.email/recurrencerulecollection), which is empty for a new recurrence.
### getRDates() {#getRDates--}
```
public final DateCollection getRDates()
```


Gets the single dates added to the series (the iCalendar RDATE parts).

Use this collection for occurrences that no rule covers, such as a meeting moved to an extra date.

**Returns:**
[DateCollection](../../com.aspose.email/datecollection) - A [DateCollection](../../com.aspose.email/datecollection), which is empty for a new recurrence.
### getRRules() {#getRRules--}
```
public final RecurrenceRuleCollection getRRules()
```


Gets the rules that generate the occurrences of the series (the iCalendar RRULE parts).

Add a rule with [RecurrenceRuleCollection.add()](../../com.aspose.email/recurrencerulecollection\#add--), which returns the new rule ready to be configured. A recurrence may carry several rules, and their occurrences are combined.

**Returns:**
[RecurrenceRuleCollection](../../com.aspose.email/recurrencerulecollection) - A [RecurrenceRuleCollection](../../com.aspose.email/recurrencerulecollection), which is empty for a new recurrence.
### getStartDate() {#getStartDate--}
```
public final Date getStartDate()
```


Gets the date the series starts from.

This property must be set before occurrences can be generated, since the rules are relative to it. The  generateOccurrences  overloads throw an [AsposeException](../../com.aspose.email/asposeexception) while it is unset.

**Returns:**
java.util.Date - The date and time of the first occurrence, written to the iCalendar DTSTART property.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returns a hash code for this instance.

**Returns:**
int - A hash code for this instance, suitable for use in hashing algorithms and data structures like a hash table.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(CalendarRecurrence left, CalendarRecurrence right) {#op-Equality-com.aspose.email.CalendarRecurrence-com.aspose.email.CalendarRecurrence-}
```
public static boolean op_Equality(CalendarRecurrence left, CalendarRecurrence right)
```


Determines whether two recurrences are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| left | [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) | The first recurrence to compare. |
| right | [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) | The second recurrence to compare. |

**Returns:**
boolean -  true  if both recurrences are equal, or both are  null ; otherwise,  false .
### op_Inequality(CalendarRecurrence left, CalendarRecurrence right) {#op-Inequality-com.aspose.email.CalendarRecurrence-com.aspose.email.CalendarRecurrence-}
```
public static boolean op_Inequality(CalendarRecurrence left, CalendarRecurrence right)
```


Determines whether two recurrences are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| left | [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) | The first recurrence to compare. |
| right | [CalendarRecurrence](../../com.aspose.email/calendarrecurrence) | The second recurrence to compare. |

**Returns:**
boolean -  true  if the recurrences differ; otherwise,  false .
### setEndDate(Date value) {#setEndDate-java.util.Date-}
```
public final void setEndDate(Date value)
```


Sets the date the first occurrence ends on.

This is the end of a single occurrence, not of the series. The end of the series is set on the rule itself, through [RecurrenceRule.getUntil()](../../com.aspose.email/recurrencerule\#getUntil--) or [RecurrenceRule.getCount()](../../com.aspose.email/recurrencerule\#getCount--).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date and time the first occurrence ends, written to the iCalendar DTEND property. |

### setStartDate(Date value) {#setStartDate-java.util.Date-}
```
public final void setStartDate(Date value)
```


Sets the date the series starts from.

This property must be set before occurrences can be generated, since the rules are relative to it. The  generateOccurrences  overloads throw an [AsposeException](../../com.aspose.email/asposeexception) while it is unset.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date and time of the first occurrence, written to the iCalendar DTSTART property. |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toiCalendar() {#toiCalendar--}
```
public final String toiCalendar()
```


Returns the recurrence as iCalendar text.

The text this method produces can be read back with \#fromiCalendar(String).fromiCalendar(String).

**Returns:**
java.lang.String - The DTSTART, RRULE, EXRULE, RDATE and EXDATE lines that describe this recurrence, separated by line breaks.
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

