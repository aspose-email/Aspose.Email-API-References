---
title: ByDay
second_title: Aspose.Email for Java API Reference
description: Represents Nth occurrence or all occurrences of the specified day of the week.
type: docs
weight: 89
url: /java/com.aspose.email/byday/
---

**Inheritance:**
java.lang.Object
```
public class ByDay
```

Represents Nth occurrence (or all occurrences) of the specified day of the week.

Corresponds to one day of the week specified in the BYDAY part of a recurrence rule.

Can be used in a monthly or yearly recurrence rule to specify the Nth occurrence (or all occurrences) of the specified day of the week in a month or year.

BYDAY=MO represents all Mondays of the month or year. To represent all occurrences, set \#getNthOccurrence().getNthOccurrence() to 0.

BYDAY=2MO represents the 2nd Monday in a month or year.

BYDAY=-1MO represents the last Monday of a month or year.

Instances are held in a [ByDayCollection](../../com.aspose.email/bydaycollection), which is what [RecurrenceRule.getByDay()](../../com.aspose.email/recurrencerule\#getByDay--) exposes.

```

 // Every Monday
 ByDay everyMonday = new ByDay(DayOfWeek.Monday);

 // The second Tuesday of the period
 ByDay secondTuesday = new ByDay(2, DayOfWeek.Tuesday);

 // The last Friday of the period
 ByDay lastFriday = new ByDay(-1, DayOfWeek.Friday);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [ByDay(int dayOfWeek)](#ByDay-int-) | Initializes a new instance of the [ByDay](../../com.aspose.email/byday) class that represents all occurrences of the specified day of the week. |
| [ByDay(int nthOccurrence, int dayOfWeek)](#ByDay-int-int-) | Initializes a new instance of the [ByDay](../../com.aspose.email/byday) class that represents the specified occurrence of a day of the week. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified Object is equal to the current Object. |
| [getClass()](#getClass--) |  |
| [getDayOfWeek()](#getDayOfWeek--) | Gets the day of the week. |
| [getNthOccurrence()](#getNthOccurrence--) | Gets the nth occurrence of the day of the week. |
| [hashCode()](#hashCode--) | GetHashCode returns a hash function for this object. |
| [isAllOccurrences()](#isAllOccurrences--) | Gets a value indicating whether this instance stands for every occurrence of its day of the week. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDayOfWeek(int value)](#setDayOfWeek-int-) | Sets the day of the week. |
| [setNthOccurrence(int value)](#setNthOccurrence-int-) | Sets the nth occurrence of the day of the week. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ByDay(int dayOfWeek) {#ByDay-int-}
```
public ByDay(int dayOfWeek)
```


Initializes a new instance of the [ByDay](../../com.aspose.email/byday) class that represents all occurrences of the specified day of the week.

\#getNthOccurrence().getNthOccurrence() is set to 0, so every such day in the period matches.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| dayOfWeek | int | A day of the week. |

### ByDay(int nthOccurrence, int dayOfWeek) {#ByDay-int-int-}
```
public ByDay(int nthOccurrence, int dayOfWeek)
```


Initializes a new instance of the [ByDay](../../com.aspose.email/byday) class that represents the specified occurrence of a day of the week.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| nthOccurrence | int | The occurrence of the day of the week, from -53 to 53; 0 means all occurrences. |
| dayOfWeek | int | A day of the week. |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDayOfWeek() {#getDayOfWeek--}
```
public final int getDayOfWeek()
```


Gets the day of the week.

**Returns:**
int - A [DayOfWeek](../../com.aspose.email/dayofweek) value, such as [DayOfWeek.Monday](../../com.aspose.email/dayofweek\#Monday).
### getNthOccurrence() {#getNthOccurrence--}
```
public final int getNthOccurrence()
```


Gets the nth occurrence of the day of the week.

Valid range for this property is from -53 to 53.

Positive values represent the Nth occurrence from the beginning of the period, for example NthOccurrence = 1 represents the 1st occurrence of the day of the week.

Negative values represent the Nth occurrence from the end of the period, for example NthOccurrence = -1 represents the last occurrence of the day of the week.

When NthOccurrence is zero, it represents all occurrences of the specified day of the week. For example, BYDAY=MO has NthOccurrence zero and represents all Mondays in the set.

**Returns:**
int - The occurrence of the day of the week, from -53 to 53; 0 means all occurrences.
### hashCode() {#hashCode--}
```
public int hashCode()
```


GetHashCode returns a hash function for this object.

**Returns:**
int - Returns a hash function for this object.
### isAllOccurrences() {#isAllOccurrences--}
```
public final boolean isAllOccurrences()
```


Gets a value indicating whether this instance stands for every occurrence of its day of the week.

**Returns:**
boolean -  true  when \#getNthOccurrence().getNthOccurrence() is zero; otherwise,  false .
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDayOfWeek(int value) {#setDayOfWeek-int-}
```
public final void setDayOfWeek(int value)
```


Sets the day of the week.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [DayOfWeek](../../com.aspose.email/dayofweek) value, such as [DayOfWeek.Monday](../../com.aspose.email/dayofweek\#Monday). |

### setNthOccurrence(int value) {#setNthOccurrence-int-}
```
public final void setNthOccurrence(int value)
```


Sets the nth occurrence of the day of the week.

Valid range for this property is from -53 to 53.

Positive values represent the Nth occurrence from the beginning of the period, for example NthOccurrence = 1 represents the 1st occurrence of the day of the week.

Negative values represent the Nth occurrence from the end of the period, for example NthOccurrence = -1 represents the last occurrence of the day of the week.

When NthOccurrence is zero, it represents all occurrences of the specified day of the week. For example, BYDAY=MO has NthOccurrence zero and represents all Mondays in the set.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The occurrence of the day of the week, from -53 to 53; 0 means all occurrences. |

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

