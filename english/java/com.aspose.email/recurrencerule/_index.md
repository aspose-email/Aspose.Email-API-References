---
title: RecurrenceRule
second_title: Aspose.Email for Java API Reference
description: Represents one recurrence or exception rule in a recurrence pattern.
type: docs
weight: 625
url: /java/com.aspose.email/recurrencerule/
---

**Inheritance:**
java.lang.Object
```
public class RecurrenceRule
```

Represents one recurrence or exception rule in a recurrence pattern.

Corresponds to RRULE or EXRULE part in iCalendar.

To construct a recurrence rule, you typically need to:

1. Specify the type of the rule in [Frequency](../../com.aspose.email/frequency).

2. Specify how the recurrence pattern ends using [EndType](../../com.aspose.email/endtype), \#getCount().getCount() or \#getUntil().getUntil().

3. Specify values in one or more ByXXX collections.

Note, that if ByXXX rule part values are found which are beyond the available scope (ie, BYMONTHDAY=30 in February), they are simply ignored.

Information, not contained in the rule, necessary to determine the various recurrence instance start time and dates are derived from [CalendarRecurrence.getStartDate()](../../com.aspose.email/calendarrecurrence\#getStartDate--). For example, "FREQ=YEARLY;BYMONTH=1" doesn't specify a specific day within the month or a time. This information would be the same as what is specified for DTSTART.

ByXXX rule parts modify the recurrence in some manner. ByXXX rule parts for a period of time which is the same or greater than the frequency generally reduce or limit the number of occurrences of the recurrence generated. For example, "FREQ=DAILY;BYMONTH=1" reduces the number of recurrence instances from all days (if BYMONTH tag is not present) to all days in January. ByXXX rule parts for a period of time less than the frequency generally increase or expand the number of occurrences of the recurrence. For example, "FREQ=YEARLY;BYMONTH=1,2" increases the number of days within the yearly recurrence set from 1 (if BYMONTH tag is not present) to 2.

If multiple ByXXX rule parts are specified, then after evaluating the specified Frequency and Interval rule parts, the ByXXX rule parts are applied to the current set of evaluated occurrences in the following order: \#getByMonth().getByMonth(), \#getByWeekNo().getByWeekNo(), \#getByYearDay().getByYearDay(), \#getByMonthDay().getByMonthDay(), [ByDay](../../com.aspose.email/byday), \#getByHour().getByHour(), \#getByMinute().getByMinute(), \#getBySecond().getBySecond() and \#getBySetPos().getBySetPos(); then \#getCount().getCount() and \#getUntil().getUntil() are evaluated.
## Constructors

| Constructor | Description |
| --- | --- |
| [RecurrenceRule()](#RecurrenceRule--) | Initializes a new instance of the [RecurrenceRule](../../com.aspose.email/recurrencerule) class that repeats daily. |
## Methods

| Method | Description |
| --- | --- |
| [equals(RecurrenceRule other)](#equals-com.aspose.email.RecurrenceRule-) | Determines whether the specified [RecurrenceRule](../../com.aspose.email/recurrencerule) is equal to this instance. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified Object is equal to the current Object. |
| [getByDay()](#getByDay--) | Gets the days of the week the occurrences fall on (the iCalendar BYDAY rule part). |
| [getByHour()](#getByHour--) | Gets the hours of the day the occurrences fall on (the iCalendar BYHOUR rule part). |
| [getByMinute()](#getByMinute--) | Gets the minutes within an hour the occurrences fall on (the iCalendar BYMINUTE rule part). |
| [getByMonth()](#getByMonth--) | Gets the months of the year the occurrences fall in (the iCalendar BYMONTH rule part). |
| [getByMonthDay()](#getByMonthDay--) | Gets the days of the month the occurrences fall on (the iCalendar BYMONTHDAY rule part). |
| [getBySecond()](#getBySecond--) | Gets the seconds within a minute the occurrences fall on (the iCalendar BYSECOND rule part). |
| [getBySetPos()](#getBySetPos--) | Gets the positions within the set of occurrences that the other rule parts produce (the iCalendar BYSETPOS rule part). |
| [getByWeekNo()](#getByWeekNo--) | Gets the weeks of the year the occurrences fall in (the iCalendar BYWEEKNO rule part). |
| [getByYearDay()](#getByYearDay--) | Gets the days of the year the occurrences fall on (the iCalendar BYYEARDAY rule part). |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Gets the number of occurrences after which the recurrence ends. |
| [getEndType()](#getEndType--) | Gets how the recurrence rule ends. |
| [getFrequency()](#getFrequency--) | Gets the frequency of the recurrence rule: the unit of time its interval is counted in. |
| [getFriendlyText()](#getFriendlyText--) | Gets the rule as iCalendar recurrence-rule text. |
| [getInterval()](#getInterval--) | Gets the number of frequency units between two occurrences. |
| [getUntil()](#getUntil--) | Gets the date the recurrence ends on. |
| [getWeekStart()](#getWeekStart--) | Gets the day a week starts on. |
| [hashCode()](#hashCode--) | GetHashCode returns a hash function for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCount(int value)](#setCount-int-) | Sets the number of occurrences after which the recurrence ends. |
| [setEndType(int value)](#setEndType-int-) | Sets how the recurrence rule ends. |
| [setFrequency(int value)](#setFrequency-int-) | Sets the frequency of the recurrence rule: the unit of time its interval is counted in. |
| [setInterval(int value)](#setInterval-int-) | Sets the number of frequency units between two occurrences. |
| [setUntil(Date value)](#setUntil-java.util.Date-) | Sets the date the recurrence ends on. |
| [setWeekStart(int value)](#setWeekStart-int-) | Sets the day a week starts on. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### RecurrenceRule() {#RecurrenceRule--}
```
public RecurrenceRule()
```


Initializes a new instance of the [RecurrenceRule](../../com.aspose.email/recurrencerule) class that repeats daily.

\#getFrequency().getFrequency() starts as [Frequency.Daily](../../com.aspose.email/frequency\#Daily) and \#getWeekStart().getWeekStart() as [DayOfWeek.Monday](../../com.aspose.email/dayofweek\#Monday). The rule has no end, so set \#getCount().getCount() or \#getUntil().getUntil() unless the series is meant to run forever.

### equals(RecurrenceRule other) {#equals-com.aspose.email.RecurrenceRule-}
```
public boolean equals(RecurrenceRule other)
```


Determines whether the specified [RecurrenceRule](../../com.aspose.email/recurrencerule) is equal to this instance.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [RecurrenceRule](../../com.aspose.email/recurrencerule) | The [RecurrenceRule](../../com.aspose.email/recurrencerule) to compare with this instance. |

**Returns:**
boolean -  true  if the specified [RecurrenceRule](../../com.aspose.email/recurrencerule) is equal to this instance; otherwise,  false .
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### getByDay() {#getByDay--}
```
public final ByDayCollection getByDay()
```


Gets the days of the week the occurrences fall on (the iCalendar BYDAY rule part).

Use the  add  overloads of the collection: one takes a day of the week on its own, another takes it together with the occurrence to pick.

**Returns:**
[ByDayCollection](../../com.aspose.email/bydaycollection) - A [ByDayCollection](../../com.aspose.email/bydaycollection) whose items may also pick a particular occurrence of a day, such as the last Friday.
### getByHour() {#getByHour--}
```
public final ByNumberCollection getByHour()
```


Gets the hours of the day the occurrences fall on (the iCalendar BYHOUR rule part).

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 0 to 23.
### getByMinute() {#getByMinute--}
```
public final ByNumberCollection getByMinute()
```


Gets the minutes within an hour the occurrences fall on (the iCalendar BYMINUTE rule part).

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 0 to 59.
### getByMonth() {#getByMonth--}
```
public final ByNumberCollection getByMonth()
```


Gets the months of the year the occurrences fall in (the iCalendar BYMONTH rule part).

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 1 for January to 12 for December.
### getByMonthDay() {#getByMonthDay--}
```
public final ByNumberCollection getByMonthDay()
```


Gets the days of the month the occurrences fall on (the iCalendar BYMONTHDAY rule part).

A day that a given month does not have is skipped, so 31 produces no occurrence in February.

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 1 to 31, or from -1 to -31 to count back from the end of the month.
### getBySecond() {#getBySecond--}
```
public final ByNumberCollection getBySecond()
```


Gets the seconds within a minute the occurrences fall on (the iCalendar BYSECOND rule part).

Adding seconds to a rule whose frequency is coarser than a second widens the set of occurrences, so a daily rule with two seconds listed produces two occurrences a day.

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 0 to 59.
### getBySetPos() {#getBySetPos--}
```
public final ByNumberCollection getBySetPos()
```


Gets the positions within the set of occurrences that the other rule parts produce (the iCalendar BYSETPOS rule part).

This rule part is applied last, after every other ByXXX part, which is what makes a pattern such as "the second-to-last working day of the month" possible.

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 1 to 366, or from -1 to -366 to count back from the end of the set.
### getByWeekNo() {#getByWeekNo--}
```
public final ByNumberCollection getByWeekNo()
```


Gets the weeks of the year the occurrences fall in (the iCalendar BYWEEKNO rule part).

Which week is the first one depends on \#getWeekStart().getWeekStart(). This rule part is only valid for a yearly frequency.

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 1 to 53, or from -1 to -53 to count back from the end of the year.
### getByYearDay() {#getByYearDay--}
```
public final ByNumberCollection getByYearDay()
```


Gets the days of the year the occurrences fall on (the iCalendar BYYEARDAY rule part).

**Returns:**
[ByNumberCollection](../../com.aspose.email/bynumbercollection) - A [ByNumberCollection](../../com.aspose.email/bynumbercollection) that accepts values from 1 to 366, or from -1 to -366 to count back from the end of the year.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public final int getCount()
```


Gets the number of occurrences after which the recurrence ends.

Setting this property also sets \#getEndType().getEndType() to [EndType.Count](../../com.aspose.email/endtype\#Count). It is written to the iCalendar COUNT rule part, which cannot appear together with UNTIL, so assigning \#getUntil().getUntil() afterwards replaces this way of ending the rule.

**Returns:**
int - A positive number of occurrences, counting the first one.
### getEndType() {#getEndType--}
```
public final int getEndType()
```


Gets how the recurrence rule ends.

Setting \#getCount().getCount() or \#getUntil().getUntil() also sets this property to the matching value, so it rarely needs to be assigned directly.

**Returns:**
int - An \#getEndType().getEndType() value; the default is [EndType.None](../../com.aspose.email/endtype\#None), which means the rule has no end.
### getFrequency() {#getFrequency--}
```
public final int getFrequency()
```


Gets the frequency of the recurrence rule: the unit of time its interval is counted in.

The frequency is written to the iCalendar FREQ rule part and decides which of the ByXXX collections narrow the set of occurrences and which widen it.

**Returns:**
int - A \#getFrequency().getFrequency() value; the default is [Frequency.Daily](../../com.aspose.email/frequency\#Daily).
### getFriendlyText() {#getFriendlyText--}
```
public final String getFriendlyText()
```


Gets the rule as iCalendar recurrence-rule text.

The text is built from the current state of the rule every time the property is read.

**Returns:**
java.lang.String - The rule parts separated by semicolons, for example "FREQ=MONTHLY;COUNT=10;BYDAY=1FR".
### getInterval() {#getInterval--}
```
public final int getInterval()
```


Gets the number of frequency units between two occurrences.

The interval is written to the iCalendar INTERVAL rule part and is counted in the unit given by \#getFrequency().getFrequency().

**Returns:**
int - A positive number, for example 2 with a weekly frequency for every second week; the default is 1.
### getUntil() {#getUntil--}
```
public final Date getUntil()
```


Gets the date the recurrence ends on.

Setting this property also sets \#getEndType().getEndType() to [EndType.Until](../../com.aspose.email/endtype\#Until). It is written to the iCalendar UNTIL rule part, which cannot appear together with COUNT, so assigning \#getCount().getCount() afterwards replaces this way of ending the rule.

**Returns:**
java.util.Date - The last date an occurrence may fall on; the default is  DateTime.MaxValue .
### getWeekStart() {#getWeekStart--}
```
public final int getWeekStart()
```


Gets the day a week starts on.

This value is written to the iCalendar WKST rule part. It matters for a weekly rule whose \#getInterval().getInterval() is greater than one, and for \#getByWeekNo().getByWeekNo(), because both count weeks from this day.

**Returns:**
int - A [DayOfWeek](../../com.aspose.email/dayofweek) value; the default is [DayOfWeek.Monday](../../com.aspose.email/dayofweek\#Monday).
### hashCode() {#hashCode--}
```
public int hashCode()
```


GetHashCode returns a hash function for this object.

**Returns:**
int - Returns a hash function for this object.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setCount(int value) {#setCount-int-}
```
public final void setCount(int value)
```


Sets the number of occurrences after which the recurrence ends.

Setting this property also sets \#getEndType().getEndType() to [EndType.Count](../../com.aspose.email/endtype\#Count). It is written to the iCalendar COUNT rule part, which cannot appear together with UNTIL, so assigning \#getUntil().getUntil() afterwards replaces this way of ending the rule.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A positive number of occurrences, counting the first one. |

### setEndType(int value) {#setEndType-int-}
```
public final void setEndType(int value)
```


Sets how the recurrence rule ends.

Setting \#getCount().getCount() or \#getUntil().getUntil() also sets this property to the matching value, so it rarely needs to be assigned directly.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | An \#getEndType().getEndType() value; the default is [EndType.None](../../com.aspose.email/endtype\#None), which means the rule has no end. |

### setFrequency(int value) {#setFrequency-int-}
```
public final void setFrequency(int value)
```


Sets the frequency of the recurrence rule: the unit of time its interval is counted in.

The frequency is written to the iCalendar FREQ rule part and decides which of the ByXXX collections narrow the set of occurrences and which widen it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A \#getFrequency().getFrequency() value; the default is [Frequency.Daily](../../com.aspose.email/frequency\#Daily). |

### setInterval(int value) {#setInterval-int-}
```
public final void setInterval(int value)
```


Sets the number of frequency units between two occurrences.

The interval is written to the iCalendar INTERVAL rule part and is counted in the unit given by \#getFrequency().getFrequency().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A positive number, for example 2 with a weekly frequency for every second week; the default is 1. |

### setUntil(Date value) {#setUntil-java.util.Date-}
```
public final void setUntil(Date value)
```


Sets the date the recurrence ends on.

Setting this property also sets \#getEndType().getEndType() to [EndType.Until](../../com.aspose.email/endtype\#Until). It is written to the iCalendar UNTIL rule part, which cannot appear together with COUNT, so assigning \#getCount().getCount() afterwards replaces this way of ending the rule.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The last date an occurrence may fall on; the default is  DateTime.MaxValue . |

### setWeekStart(int value) {#setWeekStart-int-}
```
public final void setWeekStart(int value)
```


Sets the day a week starts on.

This value is written to the iCalendar WKST rule part. It matters for a weekly rule whose \#getInterval().getInterval() is greater than one, and for \#getByWeekNo().getByWeekNo(), because both count weeks from this day.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [DayOfWeek](../../com.aspose.email/dayofweek) value; the default is [DayOfWeek.Monday](../../com.aspose.email/dayofweek\#Monday). |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

