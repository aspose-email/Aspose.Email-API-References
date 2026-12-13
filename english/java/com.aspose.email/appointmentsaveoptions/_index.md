---
title: AppointmentSaveOptions
second_title: Aspose.Email for Java API Reference
description: The base class for appointment save options use  or .
type: docs
weight: 48
url: /java/com.aspose.email/appointmentsaveoptions/
---

**Inheritance:**
java.lang.Object
```
public abstract class AppointmentSaveOptions
```

The base class for appointment save options; use [AppointmentIcsSaveOptions](../../com.aspose.email/appointmenticssaveoptions) or [AppointmentMsgSaveOptions](../../com.aspose.email/appointmentmsgsaveoptions).

This abstract class provides the base functionality for saving appointments to different formats. You should not instantiate this class directly; instead, use one of its derived classes:

 *  [AppointmentIcsSaveOptions](../../com.aspose.email/appointmenticssaveoptions) for saving to iCalendar (ICS) format
 *  [AppointmentMsgSaveOptions](../../com.aspose.email/appointmentmsgsaveoptions) for saving to Outlook message (MSG) format

```

 Appointment appointment = new Appointment("Meeting",
         new java.util.GregorianCalendar(2026, java.util.Calendar.OCTOBER, 31, 14, 0, 0).getTime(),
         new java.util.GregorianCalendar(2026, java.util.Calendar.OCTOBER, 31, 15, 0, 0).getTime(),
         organizer, attendees);

 // Use AppointmentIcsSaveOptions for ICS format
 appointment.save("appointment.ics", new AppointmentIcsSaveOptions());

 // Use AppointmentMsgSaveOptions for MSG format
 appointment.save("appointment.msg", new AppointmentMsgSaveOptions());
 
```
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getSaveFormat()](#getSaveFormat--) | Gets the format to which the appointment will be saved. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getSaveFormat() {#getSaveFormat--}
```
public final int getSaveFormat()
```


Gets the format to which the appointment will be saved.

**Returns:**
int - An [AppointmentSaveFormat](../../com.aspose.email/appointmentsaveformat) value indicating the save format.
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

