---
title: YearlyRecurrencePattern
second_title: Aspose.Email for Java API Reference
description: Represents a recurrence pattern of yearly recurrence type an event that repeats on a day of a given month.
type: docs
weight: 778
url: /java/com.aspose.email/yearlyrecurrencepattern/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.RecurrencePattern](../../com.aspose.email/recurrencepattern)
```
public class YearlyRecurrencePattern extends RecurrencePattern
```

Represents a recurrence pattern of yearly recurrence type: an event that repeats on a day of a given month.

\#getStartMonth().getStartMonth() says which month the event falls in, and the day within that month is picked in one of two mutually exclusive ways:

 *  By date, through \#getStartOffset().getStartOffset(): the 1st of January, or the 2nd day from the end of December.
 *  By position, through \#getStartPosition().getStartPosition() and \#getStartDay().getStartDay(): the last Thursday of November.

This pattern suits anniversaries and public holidays, both the fixed ones and those that fall on a given weekday.

This example shows both ways of picking the day.

```

 // Every 1 January
 appointment.setRecurrence(new YearlyRecurrencePattern(1, CalendarMonth.January));

 // The last Thursday of every November
 appointment.setRecurrence(new YearlyRecurrencePattern(
         CalendarDay.Thursday, CalendarMonth.Novemeber, DayPosition.Last));
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [YearlyRecurrencePattern()](#YearlyRecurrencePattern--) | Initializes a new instance of the [YearlyRecurrencePattern](../../com.aspose.email/yearlyrecurrencepattern) class with no month and no day selected. |
| [YearlyRecurrencePattern(int startOffset, int startMonth)](#YearlyRecurrencePattern-int-int-) | Initializes a new instance of the [YearlyRecurrencePattern](../../com.aspose.email/yearlyrecurrencepattern) class that repeats on a day picked by date. |
| [YearlyRecurrencePattern(int startDay, int startMonth, int startPosition)](#YearlyRecurrencePattern-int-int-int-) | Initializes a new instance of the [YearlyRecurrencePattern](../../com.aspose.email/yearlyrecurrencepattern) class that repeats on a day picked by its position in the month. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEndDate()](#getEndDate--) | Gets the date the recurrence ends on. |
| [getInterval()](#getInterval--) | Gets the number of recurrence units between two occurrences. |
| [getOccurs()](#getOccurs--) | Gets the number of occurrences after which the recurrence ends. |
| [getStartDay()](#getStartDay--) | Gets the day of the week the event falls on. |
| [getStartMonth()](#getStartMonth--) | Gets the month the event falls in. |
| [getStartOffset()](#getStartOffset--) | Gets the day of the month the event falls on. |
| [getStartPosition()](#getStartPosition--) | Gets which occurrence of \#getStartDay().getStartDay() within the month the event falls on. |
| [getWeekStart()](#getWeekStart--) | Gets the day a week starts on. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | Sets the date the recurrence ends on. |
| [setInterval(int value)](#setInterval-int-) | Sets the number of recurrence units between two occurrences. |
| [setOccurs(int value)](#setOccurs-int-) | Sets the number of occurrences after which the recurrence ends. |
| [setStartDay(int value)](#setStartDay-int-) | Sets the day of the week the event falls on. |
| [setStartMonth(int value)](#setStartMonth-int-) | Sets the month the event falls in. |
| [setStartOffset(int value)](#setStartOffset-int-) | Sets the day of the month the event falls on. |
| [setStartPosition(int value)](#setStartPosition-int-) | Sets which occurrence of \#getStartDay().getStartDay() within the month the event falls on. |
| [setWeekStart(int value)](#setWeekStart-int-) | Sets the day a week starts on. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [to_RecurrencePattern(String value)](#to-RecurrencePattern-java.lang.String-) | Converts the string representation of a recurrence rule in iCalendar format to a [RecurrencePattern](../../com.aspose.email/recurrencepattern). |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### YearlyRecurrencePattern() {#YearlyRecurrencePattern--}
```
public YearlyRecurrencePattern()
```


Initializes a new instance of the [YearlyRecurrencePattern](../../com.aspose.email/yearlyrecurrencepattern) class with no month and no day selected.

Set \#getStartMonth().getStartMonth() and then either \#getStartOffset().getStartOffset(), or \#getStartPosition().getStartPosition() together with \#getStartDay().getStartDay(), on the new instance.

### YearlyRecurrencePattern(int startOffset, int startMonth) {#YearlyRecurrencePattern-int-int-}
```
public YearlyRecurrencePattern(int startOffset, int startMonth)
```


Initializes a new instance of the [YearlyRecurrencePattern](../../com.aspose.email/yearlyrecurrencepattern) class that repeats on a day picked by date.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| startOffset | int | The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month. |
| startMonth | int | The month the event falls in. |

### YearlyRecurrencePattern(int startDay, int startMonth, int startPosition) {#YearlyRecurrencePattern-int-int-int-}
```
public YearlyRecurrencePattern(int startDay, int startMonth, int startPosition)
```


Initializes a new instance of the [YearlyRecurrencePattern](../../com.aspose.email/yearlyrecurrencepattern) class that repeats on a day picked by its position in the month.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| startDay | int | The day of the week, or a group of days such as [CalendarDay.WeekDay](../../com.aspose.email/calendarday\#WeekDay). |
| startMonth | int | The month the event falls in. |
| startPosition | int | Which occurrence of the day within that month the event falls on. |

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


Gets the date the recurrence ends on.

Set either this property or \#getOccurs().getOccurs(), since iCalendar does not allow a rule to carry both.

**Returns:**
java.util.Date - The last date an occurrence may fall on, or  DateTime.MinValue  when the pattern is not limited this way.
### getInterval() {#getInterval--}
```
public final int getInterval()
```


Gets the number of recurrence units between two occurrences.

The unit depends on the derived class: days for [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern), weeks for [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern), and so on.

**Returns:**
int - The interval in units of the frequency of the pattern, for example 2 for every second week, or -1 when no interval is set, which the calendar reads as every unit.
### getOccurs() {#getOccurs--}
```
public final int getOccurs()
```


Gets the number of occurrences after which the recurrence ends.

Set either this property or \#getEndDate().getEndDate(), since iCalendar does not allow a rule to carry both.

**Returns:**
int - The total number of occurrences, counting the first one, or 0 when the pattern is not limited this way.
### getStartDay() {#getStartDay--}
```
public final int getStartDay()
```


Gets the day of the week the event falls on.

Use this property together with \#getStartPosition().getStartPosition(), which says which occurrence of the day within \#getStartMonth().getStartMonth() to take. It is an alternative to \#getStartOffset().getStartOffset(), not an addition to it.

**Returns:**
int - A [CalendarDay](../../com.aspose.email/calendarday) value, which may be a group of days such as [CalendarDay.WeekDay](../../com.aspose.email/calendarday\#WeekDay).
### getStartMonth() {#getStartMonth--}
```
public final int getStartMonth()
```


Gets the month the event falls in.

The month is written to the iCalendar BYMONTH property.

**Returns:**
int - A [CalendarMonth](../../com.aspose.email/calendarmonth) value, or [CalendarMonth.None](../../com.aspose.email/calendarmonth\#None) when no month is set.
### getStartOffset() {#getStartOffset--}
```
public final int getStartOffset()
```


Gets the day of the month the event falls on.

A month that is shorter than the chosen day has no occurrence, so 30 February never produces an event.

**Returns:**
int - The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month; 0 means that the day is picked by \#getStartPosition().getStartPosition() and \#getStartDay().getStartDay() instead.
### getStartPosition() {#getStartPosition--}
```
public final int getStartPosition()
```


Gets which occurrence of \#getStartDay().getStartDay() within the month the event falls on.

Use this property together with \#getStartDay().getStartDay(). It is an alternative to \#getStartOffset().getStartOffset(), not an addition to it.

**Returns:**
int - A [DayPosition](../../com.aspose.email/dayposition) value, for example [DayPosition.Last](../../com.aspose.email/dayposition\#Last) for the last such day of the month.
### getWeekStart() {#getWeekStart--}
```
public final int getWeekStart()
```


Gets the day a week starts on.

This value is written to the iCalendar WKST property. It changes which occurrences a weekly pattern with an interval greater than one produces, because the weeks to skip are counted from this day.

**Returns:**
int - A [CalendarDay](../../com.aspose.email/calendarday) value; the default is [CalendarDay.Monday](../../com.aspose.email/calendarday\#Monday).
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setEndDate(Date value) {#setEndDate-java.util.Date-}
```
public final void setEndDate(Date value)
```


Sets the date the recurrence ends on.

Set either this property or \#getOccurs().getOccurs(), since iCalendar does not allow a rule to carry both.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The last date an occurrence may fall on, or  DateTime.MinValue  when the pattern is not limited this way. |

### setInterval(int value) {#setInterval-int-}
```
public final void setInterval(int value)
```


Sets the number of recurrence units between two occurrences.

The unit depends on the derived class: days for [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern), weeks for [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern), and so on.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The interval in units of the frequency of the pattern, for example 2 for every second week, or -1 when no interval is set, which the calendar reads as every unit. |

### setOccurs(int value) {#setOccurs-int-}
```
public final void setOccurs(int value)
```


Sets the number of occurrences after which the recurrence ends.

Set either this property or \#getEndDate().getEndDate(), since iCalendar does not allow a rule to carry both.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The total number of occurrences, counting the first one, or 0 when the pattern is not limited this way. |

### setStartDay(int value) {#setStartDay-int-}
```
public final void setStartDay(int value)
```


Sets the day of the week the event falls on.

Use this property together with \#getStartPosition().getStartPosition(), which says which occurrence of the day within \#getStartMonth().getStartMonth() to take. It is an alternative to \#getStartOffset().getStartOffset(), not an addition to it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [CalendarDay](../../com.aspose.email/calendarday) value, which may be a group of days such as [CalendarDay.WeekDay](../../com.aspose.email/calendarday\#WeekDay). |

### setStartMonth(int value) {#setStartMonth-int-}
```
public final void setStartMonth(int value)
```


Sets the month the event falls in.

The month is written to the iCalendar BYMONTH property.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [CalendarMonth](../../com.aspose.email/calendarmonth) value, or [CalendarMonth.None](../../com.aspose.email/calendarmonth\#None) when no month is set. |

### setStartOffset(int value) {#setStartOffset-int-}
```
public final void setStartOffset(int value)
```


Sets the day of the month the event falls on.

A month that is shorter than the chosen day has no occurrence, so 30 February never produces an event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month; 0 means that the day is picked by \#getStartPosition().getStartPosition() and \#getStartDay().getStartDay() instead. |

### setStartPosition(int value) {#setStartPosition-int-}
```
public final void setStartPosition(int value)
```


Sets which occurrence of \#getStartDay().getStartDay() within the month the event falls on.

Use this property together with \#getStartDay().getStartDay(). It is an alternative to \#getStartOffset().getStartOffset(), not an addition to it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [DayPosition](../../com.aspose.email/dayposition) value, for example [DayPosition.Last](../../com.aspose.email/dayposition\#Last) for the last such day of the month. |

### setWeekStart(int value) {#setWeekStart-int-}
```
public final void setWeekStart(int value)
```


Sets the day a week starts on.

This value is written to the iCalendar WKST property. It changes which occurrences a weekly pattern with an interval greater than one produces, because the weeks to skip are counted from this day.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [CalendarDay](../../com.aspose.email/calendarday) value; the default is [CalendarDay.Monday](../../com.aspose.email/calendarday\#Monday). |

### toString() {#toString--}
```
public String toString()
```


Returns a string that represents the current object.

**Returns:**
java.lang.String - The pattern as an iCalendar recurrence rule, for example "FREQ=WEEKLY;COUNT=10;WKST=MO".
### to_RecurrencePattern(String value) {#to-RecurrencePattern-java.lang.String-}
```
public static RecurrencePattern to_RecurrencePattern(String value)
```


Converts the string representation of a recurrence rule in iCalendar format to a [RecurrencePattern](../../com.aspose.email/recurrencepattern).

The type of the result follows the frequency of the rule, so a weekly rule yields a [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern).

```

 appointment.setRecurrence(RecurrencePattern.to_RecurrencePattern("FREQ=DAILY;COUNT=10"));
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The iCalendar recurrence rule to parse, for example "FREQ=DAILY;COUNT=10". |

**Returns:**
[RecurrencePattern](../../com.aspose.email/recurrencepattern) - The pattern the rule describes, or  null  when  value  is  null  or blank.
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

