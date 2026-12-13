---
title: DailyRecurrencePattern
second_title: Aspose.Email for Java API Reference
description: Represents a recurrence pattern of daily recurrence type an event that repeats every day or every few days.
type: docs
weight: 137
url: /java/com.aspose.email/dailyrecurrencepattern/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.RecurrencePattern](../../com.aspose.email/recurrencepattern)
```
public class DailyRecurrencePattern extends RecurrencePattern
```

Represents a recurrence pattern of daily recurrence type: an event that repeats every day or every few days.

This is the simplest pattern: [RecurrencePattern.getInterval()](../../com.aspose.email/recurrencepattern\#getInterval--) says how many days lie between two occurrences, and the pattern ends either on [RecurrencePattern.getEndDate()](../../com.aspose.email/recurrencepattern\#getEndDate--) or after [RecurrencePattern.getOccurs()](../../com.aspose.email/recurrencepattern\#getOccurs--) occurrences.

For an event that happens only on working days, use [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) with [CalendarDay.WeekDay](../../com.aspose.email/calendarday\#WeekDay) instead.

This example repeats an event every third day, five times in all.

```

 appointment.setRecurrence(new DailyRecurrencePattern(5, 3));

 // RRULE:FREQ=DAILY;COUNT=5;INTERVAL=3;WKST=MO
 System.out.println(appointment.getRecurrence().toString());
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [DailyRecurrencePattern(Date endDate)](#DailyRecurrencePattern-java.util.Date-) | Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class that ends on the specified date. |
| [DailyRecurrencePattern(int occurs)](#DailyRecurrencePattern-int-) | Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class that ends after the specified number of occurrences. |
| [DailyRecurrencePattern(Date endDate, int interval)](#DailyRecurrencePattern-java.util.Date-int-) | Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class with the specified end date and interval. |
| [DailyRecurrencePattern(int occurs, int interval)](#DailyRecurrencePattern-int-int-) | Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class with the specified number of occurrences and interval. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEndDate()](#getEndDate--) | Gets the date the recurrence ends on. |
| [getInterval()](#getInterval--) | Gets the number of recurrence units between two occurrences. |
| [getOccurs()](#getOccurs--) | Gets the number of occurrences after which the recurrence ends. |
| [getWeekStart()](#getWeekStart--) | Gets the day a week starts on. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | Sets the date the recurrence ends on. |
| [setInterval(int value)](#setInterval-int-) | Sets the number of recurrence units between two occurrences. |
| [setOccurs(int value)](#setOccurs-int-) | Sets the number of occurrences after which the recurrence ends. |
| [setWeekStart(int value)](#setWeekStart-int-) | Sets the day a week starts on. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [to_RecurrencePattern(String value)](#to-RecurrencePattern-java.lang.String-) | Converts the string representation of a recurrence rule in iCalendar format to a [RecurrencePattern](../../com.aspose.email/recurrencepattern). |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DailyRecurrencePattern(Date endDate) {#DailyRecurrencePattern-java.util.Date-}
```
public DailyRecurrencePattern(Date endDate)
```


Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class that ends on the specified date.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| endDate | java.util.Date | The date the recurrence ends on. |

### DailyRecurrencePattern(int occurs) {#DailyRecurrencePattern-int-}
```
public DailyRecurrencePattern(int occurs)
```


Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class that ends after the specified number of occurrences.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| occurs | int | The number of occurrences, counting the first one. |

### DailyRecurrencePattern(Date endDate, int interval) {#DailyRecurrencePattern-java.util.Date-int-}
```
public DailyRecurrencePattern(Date endDate, int interval)
```


Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class with the specified end date and interval.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| endDate | java.util.Date | The date the recurrence ends on. |
| interval | int | The number of days between two occurrences. |

### DailyRecurrencePattern(int occurs, int interval) {#DailyRecurrencePattern-int-int-}
```
public DailyRecurrencePattern(int occurs, int interval)
```


Initializes a new instance of the [DailyRecurrencePattern](../../com.aspose.email/dailyrecurrencepattern) class with the specified number of occurrences and interval.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| occurs | int | The number of occurrences, counting the first one. |
| interval | int | The number of days between two occurrences. |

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

