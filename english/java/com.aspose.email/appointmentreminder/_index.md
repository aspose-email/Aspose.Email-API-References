---
title: AppointmentReminder
second_title: Aspose.Email for Java API Reference
description: Represents a reminder of an event the iCalendar VALARM component.
type: docs
weight: 45
url: /java/com.aspose.email/appointmentreminder/
---

**Inheritance:**
java.lang.Object
```
public class AppointmentReminder
```

Represents a reminder of an event (the iCalendar VALARM component).

A reminder tells a calendar application to do something at a given moment before or after an event, such as display a message, play a sound or send an email. Add reminders to [Appointment.getReminders()](../../com.aspose.email/appointment\#getReminders--); an event may carry several of them.

Two properties define a reminder: \#getAction().getAction(), which says what happens, and \#getTrigger().getTrigger(), which says when it happens. Set \#getDuration().getDuration() and \#getRepeat().getRepeat() together to make the reminder fire more than once.

Use \#getDefault15MinReminder().getDefault15MinReminder() for the common case of a message shown a quarter of an hour before the start of the event.

This example adds a reminder that sends an email one hour before the event starts.

```

 AppointmentReminder reminder = new AppointmentReminder();
 reminder.setAction(ReminderAction.Email);
 reminder.setSummary("Monthly meeting");
 reminder.setDescription("The monthly meeting starts in one hour.");
 reminder.setTrigger(new ReminderTrigger(
         new ReminderDuration(-60 * 60 * 1000),
         ReminderRelated.Start));
 reminder.getAttendees().addItem(new ReminderAttendee("attendee@domain.com"));

 appointment.getReminders().addItem(reminder);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [AppointmentReminder()](#AppointmentReminder--) | Initializes a new instance of the [AppointmentReminder](../../com.aspose.email/appointmentreminder) class with empty attendee and attachment collections. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAction()](#getAction--) | Gets what happens when the reminder triggers, such as showing a message or sending an email. |
| [getAttachments()](#getAttachments--) | Gets the files attached to the reminder, such as the sound of an audio reminder. |
| [getAttendees()](#getAttendees--) | Gets the recipients of an email reminder. |
| [getClass()](#getClass--) |  |
| [getDefault15MinReminder()](#getDefault15MinReminder--) | Gets a new reminder that shows a message 15 minutes before the event starts. |
| [getDescription()](#getDescription--) | Gets the text of the reminder: the message to show, or the body of an email reminder. |
| [getDuration()](#getDuration--) | Gets the interval between repetitions of the reminder. |
| [getRepeat()](#getRepeat--) | Gets how many more times the reminder repeats after it first triggers. |
| [getSummary()](#getSummary--) | Gets a short summary of the reminder, used as the subject of an email reminder. |
| [getTrigger()](#getTrigger--) | Gets when the reminder triggers. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAction(int value)](#setAction-int-) | Sets what happens when the reminder triggers, such as showing a message or sending an email. |
| [setDescription(String value)](#setDescription-java.lang.String-) | Sets the text of the reminder: the message to show, or the body of an email reminder. |
| [setDuration(ReminderDuration value)](#setDuration-com.aspose.email.ReminderDuration-) | Sets the interval between repetitions of the reminder. |
| [setRepeat(int value)](#setRepeat-int-) | Sets how many more times the reminder repeats after it first triggers. |
| [setSummary(String value)](#setSummary-java.lang.String-) | Sets a short summary of the reminder, used as the subject of an email reminder. |
| [setTrigger(ReminderTrigger value)](#setTrigger-com.aspose.email.ReminderTrigger-) | Sets when the reminder triggers. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AppointmentReminder() {#AppointmentReminder--}
```
public AppointmentReminder()
```


Initializes a new instance of the [AppointmentReminder](../../com.aspose.email/appointmentreminder) class with empty attendee and attachment collections.

Set at least \#getAction().getAction() and \#getTrigger().getTrigger() on the new instance, since a reminder without them does nothing.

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
### getAction() {#getAction--}
```
public final int getAction()
```


Gets what happens when the reminder triggers, such as showing a message or sending an email.

The action decides which of the other properties are used: [ReminderAction.Display](../../com.aspose.email/reminderaction\#Display) needs \#getDescription().getDescription(), [ReminderAction.Email](../../com.aspose.email/reminderaction\#Email) needs \#getSummary().getSummary(), \#getDescription().getDescription() and \#getAttendees().getAttendees(), and [ReminderAction.Audio](../../com.aspose.email/reminderaction\#Audio) may use a sound file from \#getAttachments().getAttachments().

**Returns:**
int - A [ReminderAction](../../com.aspose.email/reminderaction) value; the default is [ReminderAction.None](../../com.aspose.email/reminderaction\#None).
### getAttachments() {#getAttachments--}
```
public final ReminderAttachmentCollection getAttachments()
```


Gets the files attached to the reminder, such as the sound of an audio reminder.

The collection has no setter, but its contents can be changed. An audio reminder expects a single sound file, while an email reminder may carry any number of attachments.

**Returns:**
[ReminderAttachmentCollection](../../com.aspose.email/reminderattachmentcollection) - A [ReminderAttachmentCollection](../../com.aspose.email/reminderattachmentcollection) to which attachments can be added.
### getAttendees() {#getAttendees--}
```
public final ReminderAttendeeCollection getAttendees()
```


Gets the recipients of an email reminder.

The collection has no setter, but its contents can be changed. It is used only when \#getAction().getAction() is [ReminderAction.Email](../../com.aspose.email/reminderaction\#Email).

**Returns:**
[ReminderAttendeeCollection](../../com.aspose.email/reminderattendeecollection) - A [ReminderAttendeeCollection](../../com.aspose.email/reminderattendeecollection) to which recipients can be added.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefault15MinReminder() {#getDefault15MinReminder--}
```
public static AppointmentReminder getDefault15MinReminder()
```


Gets a new reminder that shows a message 15 minutes before the event starts.

Every call returns a new instance, so the reminder returned here can be changed without affecting any other event.

```

 appointment.getReminders().addItem(AppointmentReminder.getDefault15MinReminder());
 
```

**Returns:**
[AppointmentReminder](../../com.aspose.email/appointmentreminder) - An [AppointmentReminder](../../com.aspose.email/appointmentreminder) whose \#getAction().getAction() is [ReminderAction.Display](../../com.aspose.email/reminderaction\#Display) and whose \#getTrigger().getTrigger() is 15 minutes before the start of the event.
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the text of the reminder: the message to show, or the body of an email reminder.

**Returns:**
java.lang.String - The text of the reminder, written to the iCalendar DESCRIPTION property.
### getDuration() {#getDuration--}
```
public final ReminderDuration getDuration()
```


Gets the interval between repetitions of the reminder. Use it together with \#getRepeat().getRepeat().

The duration is written only when \#getRepeat().getRepeat() is greater than zero, since a repetition interval has no meaning on its own.

**Returns:**
[ReminderDuration](../../com.aspose.email/reminderduration) - A [ReminderDuration](../../com.aspose.email/reminderduration) with the delay between two repetitions, or  null  when the reminder does not repeat.
### getRepeat() {#getRepeat--}
```
public final int getRepeat()
```


Gets how many more times the reminder repeats after it first triggers. Use it together with \#getDuration().getDuration().

This example repeats the reminder three more times, five minutes apart.

```

 reminder.setRepeat(3);
 reminder.setDuration(new ReminderDuration(5 * 60 * 1000));
 
```

**Returns:**
int - The number of additional times the reminder triggers; the default is 0.
### getSummary() {#getSummary--}
```
public final String getSummary()
```


Gets a short summary of the reminder, used as the subject of an email reminder.

This property is used only when \#getAction().getAction() is [ReminderAction.Email](../../com.aspose.email/reminderaction\#Email).

**Returns:**
java.lang.String - The summary of the reminder, written to the iCalendar SUMMARY property.
### getTrigger() {#getTrigger--}
```
public final ReminderTrigger getTrigger()
```


Gets when the reminder triggers.

**Returns:**
[ReminderTrigger](../../com.aspose.email/remindertrigger) - A [ReminderTrigger](../../com.aspose.email/remindertrigger) that specifies either an absolute moment or an offset from the start or the end of the event.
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




### setAction(int value) {#setAction-int-}
```
public final void setAction(int value)
```


Sets what happens when the reminder triggers, such as showing a message or sending an email.

The action decides which of the other properties are used: [ReminderAction.Display](../../com.aspose.email/reminderaction\#Display) needs \#getDescription().getDescription(), [ReminderAction.Email](../../com.aspose.email/reminderaction\#Email) needs \#getSummary().getSummary(), \#getDescription().getDescription() and \#getAttendees().getAttendees(), and [ReminderAction.Audio](../../com.aspose.email/reminderaction\#Audio) may use a sound file from \#getAttachments().getAttachments().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [ReminderAction](../../com.aspose.email/reminderaction) value; the default is [ReminderAction.None](../../com.aspose.email/reminderaction\#None). |

### setDescription(String value) {#setDescription-java.lang.String-}
```
public final void setDescription(String value)
```


Sets the text of the reminder: the message to show, or the body of an email reminder.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The text of the reminder, written to the iCalendar DESCRIPTION property. |

### setDuration(ReminderDuration value) {#setDuration-com.aspose.email.ReminderDuration-}
```
public final void setDuration(ReminderDuration value)
```


Sets the interval between repetitions of the reminder. Use it together with \#getRepeat().getRepeat().

The duration is written only when \#getRepeat().getRepeat() is greater than zero, since a repetition interval has no meaning on its own.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [ReminderDuration](../../com.aspose.email/reminderduration) | A [ReminderDuration](../../com.aspose.email/reminderduration) with the delay between two repetitions, or  null  when the reminder does not repeat. |

### setRepeat(int value) {#setRepeat-int-}
```
public final void setRepeat(int value)
```


Sets how many more times the reminder repeats after it first triggers. Use it together with \#getDuration().getDuration().

This example repeats the reminder three more times, five minutes apart.

```

 reminder.setRepeat(3);
 reminder.setDuration(new ReminderDuration(5 * 60 * 1000));
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The number of additional times the reminder triggers; the default is 0. |

### setSummary(String value) {#setSummary-java.lang.String-}
```
public final void setSummary(String value)
```


Sets a short summary of the reminder, used as the subject of an email reminder.

This property is used only when \#getAction().getAction() is [ReminderAction.Email](../../com.aspose.email/reminderaction\#Email).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The summary of the reminder, written to the iCalendar SUMMARY property. |

### setTrigger(ReminderTrigger value) {#setTrigger-com.aspose.email.ReminderTrigger-}
```
public final void setTrigger(ReminderTrigger value)
```


Sets when the reminder triggers.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [ReminderTrigger](../../com.aspose.email/remindertrigger) | A [ReminderTrigger](../../com.aspose.email/remindertrigger) that specifies either an absolute moment or an offset from the start or the end of the event. |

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

