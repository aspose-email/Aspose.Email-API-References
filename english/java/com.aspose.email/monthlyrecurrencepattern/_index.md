---
title: MonthlyRecurrencePattern
second_title: Aspose.Email for Java API Reference
description: Represents a recurrence pattern of monthly recurrence type an event that repeats on a day of the month.
type: docs
weight: 552
url: /java/com.aspose.email/monthlyrecurrencepattern/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.RecurrencePattern](../../com.aspose.email/recurrencepattern)
```
public class MonthlyRecurrencePattern extends RecurrencePattern
```

Represents a recurrence pattern of monthly recurrence type: an event that repeats on a day of the month.

A monthly pattern picks its day in one of two ways, and the two are mutually exclusive:

 *  By date, through \#getStartOffset().getStartOffset(): the 15th of the month, or the 2nd from its end.
 *  By position, through \#getStartPosition().getStartPosition() and \#getStartDay().getStartDay(): the second Tuesday, or the last working day.

[RecurrencePattern.getInterval()](../../com.aspose.email/recurrencepattern\#getInterval--) says how many months lie between two occurrences, so an interval of three gives a quarterly event.

This example shows both ways of picking the day.

```

 // The 15th of every month
 appointment.setRecurrence(new MonthlyRecurrencePattern(15, 1));

 // The last Friday of every third month
 appointment.setRecurrence(new MonthlyRecurrencePattern(
         DayPosition.Last, CalendarDay.Friday, 3));
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [MonthlyRecurrencePattern()](#MonthlyRecurrencePattern--) | Initializes a new instance of the [MonthlyRecurrencePattern](../../com.aspose.email/monthlyrecurrencepattern) class with no day selected. |
| [MonthlyRecurrencePattern(int startOffset, int interval)](#MonthlyRecurrencePattern-int-int-) | Initializes a new instance of the [MonthlyRecurrencePattern](../../com.aspose.email/monthlyrecurrencepattern) class that repeats on a day picked by date. |
| [MonthlyRecurrencePattern(int startPosition, int startDay, int interval)](#MonthlyRecurrencePattern-int-int-int-) | Initializes a new instance of the [MonthlyRecurrencePattern](../../com.aspose.email/monthlyrecurrencepattern) class that repeats on a day picked by its position in the month. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEndDate()](#getEndDate--) | Gets the date the recurrence ends on. |
| [getInterval()](#getInterval--) | Gets the number of recurrence units between two occurrences. |
| [getOccurs()](#getOccurs--) | Gets the number of occurrences after which the recurrence ends. |
| [getStartDay()](#getStartDay--) | Gets the day of the week the event falls on. |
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
| [setStartOffset(int value)](#setStartOffset-int-) | Sets the day of the month the event falls on. |
| [setStartPosition(int value)](#setStartPosition-int-) | Sets which occurrence of \#getStartDay().getStartDay() within the month the event falls on. |
| [setWeekStart(int value)](#setWeekStart-int-) | Sets the day a week starts on. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [to_RecurrencePattern(String value)](#to-RecurrencePattern-java.lang.String-) | Converts the string representation of a recurrence rule in iCalendar format to a [RecurrencePattern](../../com.aspose.email/recurrencepattern). |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MonthlyRecurrencePattern() {#MonthlyRecurrencePattern--}
```
public MonthlyRecurrencePattern()
```


Initializes a new instance of the [MonthlyRecurrencePattern](../../com.aspose.email/monthlyrecurrencepattern) class with no day selected.

Set either \#getStartOffset().getStartOffset(), or \#getStartPosition().getStartPosition() together with \#getStartDay().getStartDay(), on the new instance to say which day of the month the event falls on.

### MonthlyRecurrencePattern(int startOffset, int interval) {#MonthlyRecurrencePattern-int-int-}
```
public MonthlyRecurrencePattern(int startOffset, int interval)
```


Initializes a new instance of the [MonthlyRecurrencePattern](../../com.aspose.email/monthlyrecurrencepattern) class that repeats on a day picked by date.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| startOffset | int | The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month. |
| interval | int | The number of months between two occurrences. |

### MonthlyRecurrencePattern(int startPosition, int startDay, int interval) {#MonthlyRecurrencePattern-int-int-int-}
```
public MonthlyRecurrencePattern(int startPosition, int startDay, int interval)
```


Initializes a new instance of the [MonthlyRecurrencePattern](../../com.aspose.email/monthlyrecurrencepattern) class that repeats on a day picked by its position in the month.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| startPosition | int | Which occurrence of the day within the month the event falls on. |
| startDay | int | The day of the week, or a group of days such as [CalendarDay.WeekDay](../../com.aspose.email/calendarday\#WeekDay). |
| interval | int | The number of months between two occurrences. |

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

Use this property together with \#getStartPosition().getStartPosition(), which says which occurrence of the day within the month to take. It is an alternative to \#getStartOffset().getStartOffset(), not an addition to it.

**Returns:**
int - A [CalendarDay](../../com.aspose.email/calendarday) value, which may be a group of days such as [CalendarDay.WeekDay](../../com.aspose.email/calendarday\#WeekDay).
### getStartOffset() {#getStartOffset--}
```
public final int getStartOffset()
```


Gets the day of the month the event falls on.

A month that is shorter than the chosen day has no occurrence, so the 31st produces an event in seven months of the year only. Use -1 for the last day of every month.

**Returns:**
int - The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month; 0 means that the day is picked by \#getStartPosition().getStartPosition() and \#getStartDay().getStartDay() instead.
### getStartPosition() {#getStartPosition--}
```
public final int getStartPosition()
```


Gets which occurrence of \#getStartDay().getStartDay() within the month the event falls on.

Use this property together with \#getStartDay().getStartDay(). It is an alternative to \#getStartOffset().getStartOffset(), not an addition to it.

**Returns:**
int - A [DayPosition](../../com.aspose.email/dayposition) value, for example [DayPosition.Second](../../com.aspose.email/dayposition\#Second) for the second such day of the month.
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

Use this property together with \#getStartPosition().getStartPosition(), which says which occurrence of the day within the month to take. It is an alternative to \#getStartOffset().getStartOffset(), not an addition to it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [CalendarDay](../../com.aspose.email/calendarday) value, which may be a group of days such as [CalendarDay.WeekDay](../../com.aspose.email/calendarday\#WeekDay). |

### setStartOffset(int value) {#setStartOffset-int-}
```
public final void setStartOffset(int value)
```


Sets the day of the month the event falls on.

A month that is shorter than the chosen day has no occurrence, so the 31st produces an event in seven months of the year only. Use -1 for the last day of every month.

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
| value | int | A [DayPosition](../../com.aspose.email/dayposition) value, for example [DayPosition.Second](../../com.aspose.email/dayposition\#Second) for the second such day of the month. |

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

