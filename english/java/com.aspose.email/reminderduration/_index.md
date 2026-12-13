---
title: ReminderDuration
second_title: Aspose.Email for Java API Reference
description: Represents a length of time used by a reminder trigger or as a repetition interval.
type: docs
weight: 634
url: /java/com.aspose.email/reminderduration/
---

**Inheritance:**
java.lang.Object
```
public class ReminderDuration
```

Represents a length of time used by a reminder trigger or as a repetition interval.

This class encapsulates a time duration that can be positive or negative. It's primarily used with [ReminderTrigger](../../com.aspose.email/remindertrigger) to specify when a reminder should trigger relative to an event.

Use negative durations to trigger before an event (e.g., 15 minutes before start) and positive durations to trigger after an event (e.g., 10 minutes after end).

```

 // 15 minutes before the event starts (the duration is given in milliseconds)
 ReminderTrigger beforeTrigger = new ReminderTrigger(
         new ReminderDuration(-15 * 60 * 1000),
         ReminderRelated.Start);

 // 5 minutes after the event ends
 ReminderTrigger afterTrigger = new ReminderTrigger(
         new ReminderDuration(5 * 60 * 1000),
         ReminderRelated.End);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [ReminderDuration(double duration)](#ReminderDuration-double-) | Initializes a new instance of the [ReminderDuration](../../com.aspose.email/reminderduration) class. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDuration()](#getDuration--) | Gets the length of time. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ReminderDuration(double duration) {#ReminderDuration-double-}
```
public ReminderDuration(double duration)
```


Initializes a new instance of the [ReminderDuration](../../com.aspose.email/reminderduration) class.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| duration | double | The length of time; negative for a time before the event. Only whole days, hours, minutes and seconds are kept. |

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
### getDuration() {#getDuration--}
```
public final double getDuration()
```


Gets the length of time. A negative value means a time before the start or end of the event.

**Returns:**
double - A  double  value representing the duration.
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

