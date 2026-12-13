---
title: ReminderAttendee
second_title: Aspose.Email for Java API Reference
description: Represents a recipient of an email reminder.
type: docs
weight: 632
url: /java/com.aspose.email/reminderattendee/
---

**Inheritance:**
java.lang.Object
```
public class ReminderAttendee
```

Represents a recipient of an email reminder.

Use this class to specify email recipients for email-type reminders ([ReminderAction.Email](../../com.aspose.email/reminderaction\#Email)). Each reminder can have multiple attendees specified in the [AppointmentReminder.getAttendees()](../../com.aspose.email/appointmentreminder\#getAttendees--) collection.

The email address provided is validated when the object is created to ensure it's a valid SMTP address.

```

 AppointmentReminder reminder = new AppointmentReminder();
 reminder.setAction(ReminderAction.Email);
 reminder.setDescription("Meeting starting soon");

 // Add recipients
 reminder.getAttendees().addItem(new ReminderAttendee("attendee1@domain.com"));
 reminder.getAttendees().addItem(new ReminderAttendee("attendee2@domain.com"));

 // Add to appointment
 appointment.getReminders().addItem(reminder);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [ReminderAttendee(String address)](#ReminderAttendee-java.lang.String-) | Initializes a new instance of the [ReminderAttendee](../../com.aspose.email/reminderattendee) class. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddress()](#getAddress--) | Gets the email address of the recipient. |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | Sets the email address of the recipient. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ReminderAttendee(String address) {#ReminderAttendee-java.lang.String-}
```
public ReminderAttendee(String address)
```


Initializes a new instance of the [ReminderAttendee](../../com.aspose.email/reminderattendee) class.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| address | java.lang.String | The email address of the recipient. |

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
### getAddress() {#getAddress--}
```
public final String getAddress()
```


Gets the email address of the recipient.

**Returns:**
java.lang.String - A string containing the email address.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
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




### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


Sets the email address of the recipient.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | A string containing the email address. |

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

