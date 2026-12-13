---
title: ExchangeTask
second_title: Aspose.Email for Java API Reference
description: Represents the exchange task information.
type: docs
weight: 232
url: /java/com.aspose.email/exchangetask/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.Task](../../com.aspose.email/task)
```
public final class ExchangeTask extends Task
```

Represents the exchange task information.
## Constructors

| Constructor | Description |
| --- | --- |
| [ExchangeTask()](#ExchangeTask--) | Initializes a new instance of the [ExchangeTask](../../com.aspose.email/exchangetask) class. |
## Methods

| Method | Description |
| --- | --- |
| [close()](#close--) | Releases the resources used by the task, including its attachments. |
| [dispose()](#dispose--) | Release all resources. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActualWork()](#getActualWork--) | Gets or sets an actual amount of time that is spent on a task (minutes). |
| [getAttachments()](#getAttachments--) | Gets the files attached to the task. |
| [getAttendees()](#getAttendees--) | Gets the attendees (assignees) of the task. |
| [getBillingInformation()](#getBillingInformation--) | Gets or sets a billing information for the task. |
| [getBody()](#getBody--) | Gets the plain-text body of the task. |
| [getClass()](#getClass--) |  |
| [getCompanies()](#getCompanies--) | Gets or sets a collection of companies that are associated with a task. |
| [getCompletionDate()](#getCompletionDate--) | Gets or sets the date when the user completed work on the task. |
| [getDueDate()](#getDueDate--) | Gets the date by which the user expects work on the task to be complete. |
| [getHtmlBody()](#getHtmlBody--) | Gets the HTML body of the task. |
| [getLocation()](#getLocation--) | Gets the location of the task. |
| [getMethod()](#getMethod--) | Gets the iTIP method of the task, such as a request or a publication. |
| [getMileage()](#getMileage--) | Gets or sets a mileage for a task. |
| [getOrganizer()](#getOrganizer--) | Gets the organizer of the task. |
| [getPercentComplete()](#getPercentComplete--) | Gets how much of the task is complete, in percent. |
| [getPriority()](#getPriority--) | Gets the priority of the task. |
| [getRecurrencePattern()](#getRecurrencePattern--) | Gets or sets a recurrence information for a recurring task. |
| [getRelatedTo()](#getRelatedTo--) | Gets the unique identifier of a related calendar item (the iCalendar RELATED-TO property). |
| [getReminderDate()](#getReminderDate--) | Gets or sets a task reminder date. |
| [getSequenceId()](#getSequenceId--) | Gets the revision sequence number of the task (the iCalendar SEQUENCE property). |
| [getStartDate()](#getStartDate--) | Gets the start date of the task. |
| [getStatus()](#getStatus--) | Gets the status of the user's progress on the task. |
| [getSubject()](#getSubject--) | Gets the subject of the task. |
| [getTotalWork()](#getTotalWork--) | Gets or sets a total amount of work that the user expects to work on a task. |
| [getUniqueId()](#getUniqueId--) | Gets the unique identifier of the task (the iCalendar UID property). |
| [getUniqueUri()](#getUniqueUri--) | Gets or sets an unique uri of the task. |
| [hashCode()](#hashCode--) |  |
| [isBodyHtml()](#isBodyHtml--) | Gets or sets a value indicating whether the task body is html-formatted. |
| [load(InputStream stream)](#load-java.io.InputStream-) | Loads a task from a stream of iCalendar (ICS) data. |
| [load(String filePath)](#load-java.lang.String-) | Loads a task from an iCalendar (ICS) file. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [request()](#request--) | Creates a task request to send by email. |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Saves the task to a stream in iCalendar (ICS) format. |
| [save(OutputStream stream, TaskSaveOptions saveOptions)](#save-java.io.OutputStream-com.aspose.email.TaskSaveOptions-) | Saves the task to a stream with the specified options. |
| [save(OutputStream stream, int saveFormat)](#save-java.io.OutputStream-int-) | Saves current object to the given stream using specified format. |
| [save(String filePath)](#save-java.lang.String-) | Saves the task to an iCalendar (ICS) file. |
| [save(String filePath, TaskSaveOptions saveOptions)](#save-java.lang.String-com.aspose.email.TaskSaveOptions-) | Saves the task to a file with the specified options. |
| [save(String filePath, int saveFormat)](#save-java.lang.String-int-) | Saves current object into file using specified format. |
| [setActualWork(int value)](#setActualWork-int-) | Gets or sets an actual amount of time that is spent on a task (minutes). |
| [setAttachments(AttachmentCollection value)](#setAttachments-com.aspose.email.AttachmentCollection-) | Sets the files attached to the task. |
| [setAttendees(MailAddressCollection value)](#setAttendees-com.aspose.email.MailAddressCollection-) | Sets the attendees (assignees) of the task. |
| [setBillingInformation(String value)](#setBillingInformation-java.lang.String-) | Gets or sets a billing information for the task. |
| [setBody(String value)](#setBody-java.lang.String-) | Sets the plain-text body of the task. |
| [setBodyHtml(boolean value)](#setBodyHtml-boolean-) | Gets or sets a value indicating whether the task body is html-formatted. |
| [setCompanies(System.Collections.Specialized.StringCollection value)](#setCompanies-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Gets or sets a collection of companies that are associated with a task. |
| [setCompletionDate(Date value)](#setCompletionDate-java.util.Date-) | Gets or sets the date when the user completed work on the task. |
| [setDueDate(Date value)](#setDueDate-java.util.Date-) | Sets the date by which the user expects work on the task to be complete. |
| [setHtmlBody(String value)](#setHtmlBody-java.lang.String-) | Sets the HTML body of the task. |
| [setLocation(String value)](#setLocation-java.lang.String-) | Sets the location of the task. |
| [setMethod(int value)](#setMethod-int-) | Sets the iTIP method of the task, such as a request or a publication. |
| [setMileage(String value)](#setMileage-java.lang.String-) | Gets or sets a mileage for a task. |
| [setOrganizer(MailAddress value)](#setOrganizer-com.aspose.email.MailAddress-) | Sets the organizer of the task. |
| [setPercentComplete(float value)](#setPercentComplete-float-) | Sets how much of the task is complete, in percent. |
| [setPriority(int value)](#setPriority-int-) | Sets the priority of the task. |
| [setRecurrencePattern(RecurrencePattern value)](#setRecurrencePattern-com.aspose.email.RecurrencePattern-) | Gets or sets a recurrence information for a recurring task. |
| [setRelatedTo(String value)](#setRelatedTo-java.lang.String-) | Sets the unique identifier of a related calendar item (the iCalendar RELATED-TO property). |
| [setReminderDate(Date value)](#setReminderDate-java.util.Date-) | Gets or sets a task reminder date. |
| [setSequenceId(int value)](#setSequenceId-int-) | Sets the revision sequence number of the task (the iCalendar SEQUENCE property). |
| [setStartDate(Date value)](#setStartDate-java.util.Date-) | Sets the start date of the task. |
| [setStatus(int value)](#setStatus-int-) | Sets the status of the user's progress on the task. |
| [setSubject(String value)](#setSubject-java.lang.String-) | Sets the subject of the task. |
| [setTotalWork(int value)](#setTotalWork-int-) | Gets or sets a total amount of work that the user expects to work on a task. |
| [setUniqueId(String value)](#setUniqueId-java.lang.String-) | Sets the unique identifier of the task (the iCalendar UID property). |
| [setUniqueUri(String value)](#setUniqueUri-java.lang.String-) | Gets or sets an unique uri of the task. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeTask() {#ExchangeTask--}
```
public ExchangeTask()
```


Initializes a new instance of the [ExchangeTask](../../com.aspose.email/exchangetask) class.

### close() {#close--}
```
public void close()
```


Releases the resources used by the task, including its attachments.

### dispose() {#dispose--}
```
public final void dispose()
```


Release all resources.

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
### getActualWork() {#getActualWork--}
```
public final int getActualWork()
```


Gets or sets an actual amount of time that is spent on a task (minutes).

**Returns:**
int
### getAttachments() {#getAttachments--}
```
public final AttachmentCollection getAttachments()
```


Gets the files attached to the task.

The collection is owned by the task and is released by \#close().close(), so do not keep using the attachments after the task has been disposed of.

**Returns:**
[AttachmentCollection](../../com.aspose.email/attachmentcollection) - An [AttachmentCollection](../../com.aspose.email/attachmentcollection) with the files that belong to the task.
### getAttendees() {#getAttendees--}
```
public final MailAddressCollection getAttendees()
```


Gets the attendees (assignees) of the task.

Each attendee is written as an iCalendar ATTENDEE property. A task that is assigned to someone should also have an \#getOrganizer().getOrganizer() and a \#getMethod().getMethod() of  TIPMethod.Request .

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection) - A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) with the users the task is assigned to.
### getBillingInformation() {#getBillingInformation--}
```
public final String getBillingInformation()
```


Gets or sets a billing information for the task.

**Returns:**
java.lang.String
### getBody() {#getBody--}
```
public final String getBody()
```


Gets the plain-text body of the task.

**Returns:**
java.lang.String - The detailed description of the task, written to the iCalendar DESCRIPTION property.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompanies() {#getCompanies--}
```
public final System.Collections.Specialized.StringCollection getCompanies()
```


Gets or sets a collection of companies that are associated with a task.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getCompletionDate() {#getCompletionDate--}
```
public final Date getCompletionDate()
```


Gets or sets the date when the user completed work on the task.

**Returns:**
java.util.Date
### getDueDate() {#getDueDate--}
```
public final Date getDueDate()
```


Gets the date by which the user expects work on the task to be complete.

The due date should not be earlier than \#getStartDate().getStartDate(). Calendar applications typically show a task as overdue once this date has passed and \#getStatus().getStatus() is not  TaskStatus.Complete .

**Returns:**
java.util.Date - The deadline of the task, written to the iCalendar DUE property.
### getHtmlBody() {#getHtmlBody--}
```
public final String getHtmlBody()
```


Gets the HTML body of the task.

Set \#getBody().getBody() as well, so that applications which cannot display HTML still show the description.

**Returns:**
java.lang.String - The detailed description of the task as HTML markup.
### getLocation() {#getLocation--}
```
public final String getLocation()
```


Gets the location of the task.

**Returns:**
java.lang.String - The place where the work is carried out, written to the iCalendar LOCATION property.
### getMethod() {#getMethod--}
```
public final int getMethod()
```


Gets the iTIP method of the task, such as a request or a publication.

The method tells the recipient what to do with the task:  TIPMethod.Request  assigns it,  TIPMethod.Reply  answers an assignment and  TIPMethod.Cancel  withdraws it. When the value is  TIPMethod.None , saving the task writes PUBLISH as the iCalendar METHOD.

**Returns:**
int - A [TIPMethod](../../com.aspose.email/tipmethod) value; the default is  TIPMethod.None .
### getMileage() {#getMileage--}
```
public final String getMileage()
```


Gets or sets a mileage for a task.

**Returns:**
java.lang.String
### getOrganizer() {#getOrganizer--}
```
public final MailAddress getOrganizer()
```


Gets the organizer of the task.

The organizer receives the replies of the \#getAttendees().getAttendees() and is the only participant allowed to send updates for the task.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress) - The [MailAddress](../../com.aspose.email/mailaddress) of the user who owns the task and assigns it.
### getPercentComplete() {#getPercentComplete--}
```
public final float getPercentComplete()
```


Gets how much of the task is complete, in percent.

This value is independent of \#getStatus().getStatus(), so set both when the progress changes, for example 100 together with  TaskStatus.Complete .

**Returns:**
float - A value between 0 and 100, where 0 means that no work has been done and 100 that the task is finished.
### getPriority() {#getPriority--}
```
public final int getPriority()
```


Gets the priority of the task.

The value is mapped to the numeric iCalendar PRIORITY property, where a low number means high priority.

**Returns:**
int - A [MailPriority](../../com.aspose.email/mailpriority) value; the default is  MailPriority.Normal .
### getRecurrencePattern() {#getRecurrencePattern--}
```
public final RecurrencePattern getRecurrencePattern()
```


Gets or sets a recurrence information for a recurring task.

**Returns:**
[RecurrencePattern](../../com.aspose.email/recurrencepattern)
### getRelatedTo() {#getRelatedTo--}
```
public final String getRelatedTo()
```


Gets the unique identifier of a related calendar item (the iCalendar RELATED-TO property).

Use this property to link a task to the item it belongs to, for example the parent task of a subtask or the appointment the work was agreed at.

**Returns:**
java.lang.String - The \#getUniqueId().getUniqueId() of the related item, or  null  when the task stands on its own.
### getReminderDate() {#getReminderDate--}
```
public final Date getReminderDate()
```


Gets or sets a task reminder date.

**Returns:**
java.util.Date
### getSequenceId() {#getSequenceId--}
```
public final int getSequenceId()
```


Gets the revision sequence number of the task (the iCalendar SEQUENCE property).

Increase this number every time an updated task is sent out, so that recipients can tell which revision is the most recent one.

**Returns:**
int - The revision number of the task; the default is 0.
### getStartDate() {#getStartDate--}
```
public final Date getStartDate()
```


Gets the start date of the task.

**Returns:**
java.util.Date - The date and time when work on the task begins, written to the iCalendar DTSTART property.
### getStatus() {#getStatus--}
```
public int getStatus()
```


Gets the status of the user's progress on the task.

Update \#getPercentComplete().getPercentComplete() together with the status to keep the two consistent.

**Returns:**
int - A [TaskStatus](../../com.aspose.email/taskstatus) value describing how far the work has got.
### getSubject() {#getSubject--}
```
public final String getSubject()
```


Gets the subject of the task.

**Returns:**
java.lang.String - A short description of the work to be done, written to the iCalendar SUMMARY property.
### getTotalWork() {#getTotalWork--}
```
public final int getTotalWork()
```


Gets or sets a total amount of work that the user expects to work on a task.

**Returns:**
int
### getUniqueId() {#getUniqueId--}
```
public final String getUniqueId()
```


Gets the unique identifier of the task (the iCalendar UID property).

All copies of the same task share this identifier, which is how an update or a cancellation is matched to the task it refers to. Keep it unchanged when resending a task, and give a new task an identifier of its own.

**Returns:**
java.lang.String - A globally unique identifier of the task.
### getUniqueUri() {#getUniqueUri--}
```
public final String getUniqueUri()
```


Gets or sets an unique uri of the task.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isBodyHtml() {#isBodyHtml--}
```
public final boolean isBodyHtml()
```


Gets or sets a value indicating whether the task body is html-formatted.

**Returns:**
boolean
### load(InputStream stream) {#load-java.io.InputStream-}
```
public static Task load(InputStream stream)
```


Loads a task from a stream of iCalendar (ICS) data.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |

**Returns:**
[Task](../../com.aspose.email/task) - The task read from the stream.
### load(String filePath) {#load-java.lang.String-}
```
public static Task load(String filePath)
```


Loads a task from an iCalendar (ICS) file.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the ICS file. |

**Returns:**
[Task](../../com.aspose.email/task) - The task read from the file.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### request() {#request--}
```
public final AlternateView request()
```


Creates a task request to send by email.

The METHOD is PUBLISH when \#getMethod().getMethod() is  TIPMethod.Publish , and REQUEST otherwise.

```

 Task task = new Task();
 task.setSubject("Review the API documentation");
 task.setOrganizer(new MailAddress("organizer@domain.com"));
 task.setAttendees(new MailAddressCollection());
 task.getAttendees().addMailAddress(new MailAddress("assignee@domain.com"));

 MailMessage message = new MailMessage("organizer@domain.com", "assignee@domain.com");
 message.setSubject(task.getSubject());
 message.addAlternateView(task.request());
 
```

**Returns:**
[AlternateView](../../com.aspose.email/alternateview) - An [AlternateView](../../com.aspose.email/alternateview) with the iCalendar data (text/calendar) to add to a [MailMessage](../../com.aspose.email/mailmessage).
### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public void save(OutputStream stream)
```


Saves the task to a stream in iCalendar (ICS) format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |

### save(OutputStream stream, TaskSaveOptions saveOptions) {#save-java.io.OutputStream-com.aspose.email.TaskSaveOptions-}
```
public void save(OutputStream stream, TaskSaveOptions saveOptions)
```


Saves the task to a stream with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |
| saveOptions | [TaskSaveOptions](../../com.aspose.email/tasksaveoptions) | The save options. Their type, [TaskIcsSaveOptions](../../com.aspose.email/taskicssaveoptions) or [TaskMsgSaveOptions](../../com.aspose.email/taskmsgsaveoptions), selects the format;  null  saves in iCalendar format. |

### save(OutputStream stream, int saveFormat) {#save-java.io.OutputStream-int-}
```
public void save(OutputStream stream, int saveFormat)
```


Saves current object to the given stream using specified format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | A stream to save to. |
| saveFormat | int | A save format. |

### save(String filePath) {#save-java.lang.String-}
```
public void save(String filePath)
```


Saves the task to an iCalendar (ICS) file.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |

### save(String filePath, TaskSaveOptions saveOptions) {#save-java.lang.String-com.aspose.email.TaskSaveOptions-}
```
public void save(String filePath, TaskSaveOptions saveOptions)
```


Saves the task to a file with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |
| saveOptions | [TaskSaveOptions](../../com.aspose.email/tasksaveoptions) | The save options. Their type, [TaskIcsSaveOptions](../../com.aspose.email/taskicssaveoptions) or [TaskMsgSaveOptions](../../com.aspose.email/taskmsgsaveoptions), selects the format;  null  saves in iCalendar format. |

### save(String filePath, int saveFormat) {#save-java.lang.String-int-}
```
public void save(String filePath, int saveFormat)
```


Saves current object into file using specified format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | A file name. |
| saveFormat | int | A save format. |

### setActualWork(int value) {#setActualWork-int-}
```
public final void setActualWork(int value)
```


Gets or sets an actual amount of time that is spent on a task (minutes).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setAttachments(AttachmentCollection value) {#setAttachments-com.aspose.email.AttachmentCollection-}
```
public final void setAttachments(AttachmentCollection value)
```


Sets the files attached to the task.

The collection is owned by the task and is released by \#close().close(), so do not keep using the attachments after the task has been disposed of.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AttachmentCollection](../../com.aspose.email/attachmentcollection) | An [AttachmentCollection](../../com.aspose.email/attachmentcollection) with the files that belong to the task. |

### setAttendees(MailAddressCollection value) {#setAttendees-com.aspose.email.MailAddressCollection-}
```
public final void setAttendees(MailAddressCollection value)
```


Sets the attendees (assignees) of the task.

Each attendee is written as an iCalendar ATTENDEE property. A task that is assigned to someone should also have an \#getOrganizer().getOrganizer() and a \#getMethod().getMethod() of  TIPMethod.Request .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) with the users the task is assigned to. |

### setBillingInformation(String value) {#setBillingInformation-java.lang.String-}
```
public final void setBillingInformation(String value)
```


Gets or sets a billing information for the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setBody(String value) {#setBody-java.lang.String-}
```
public final void setBody(String value)
```


Sets the plain-text body of the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The detailed description of the task, written to the iCalendar DESCRIPTION property. |

### setBodyHtml(boolean value) {#setBodyHtml-boolean-}
```
public final void setBodyHtml(boolean value)
```


Gets or sets a value indicating whether the task body is html-formatted.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setCompanies(System.Collections.Specialized.StringCollection value) {#setCompanies-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setCompanies(System.Collections.Specialized.StringCollection value)
```


Gets or sets a collection of companies that are associated with a task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setCompletionDate(Date value) {#setCompletionDate-java.util.Date-}
```
public final void setCompletionDate(Date value)
```


Gets or sets the date when the user completed work on the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date |  |

### setDueDate(Date value) {#setDueDate-java.util.Date-}
```
public final void setDueDate(Date value)
```


Sets the date by which the user expects work on the task to be complete.

The due date should not be earlier than \#getStartDate().getStartDate(). Calendar applications typically show a task as overdue once this date has passed and \#getStatus().getStatus() is not  TaskStatus.Complete .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The deadline of the task, written to the iCalendar DUE property. |

### setHtmlBody(String value) {#setHtmlBody-java.lang.String-}
```
public final void setHtmlBody(String value)
```


Sets the HTML body of the task.

Set \#getBody().getBody() as well, so that applications which cannot display HTML still show the description.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The detailed description of the task as HTML markup. |

### setLocation(String value) {#setLocation-java.lang.String-}
```
public final void setLocation(String value)
```


Sets the location of the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The place where the work is carried out, written to the iCalendar LOCATION property. |

### setMethod(int value) {#setMethod-int-}
```
public final void setMethod(int value)
```


Sets the iTIP method of the task, such as a request or a publication.

The method tells the recipient what to do with the task:  TIPMethod.Request  assigns it,  TIPMethod.Reply  answers an assignment and  TIPMethod.Cancel  withdraws it. When the value is  TIPMethod.None , saving the task writes PUBLISH as the iCalendar METHOD.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [TIPMethod](../../com.aspose.email/tipmethod) value; the default is  TIPMethod.None . |

### setMileage(String value) {#setMileage-java.lang.String-}
```
public final void setMileage(String value)
```


Gets or sets a mileage for a task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setOrganizer(MailAddress value) {#setOrganizer-com.aspose.email.MailAddress-}
```
public final void setOrganizer(MailAddress value)
```


Sets the organizer of the task.

The organizer receives the replies of the \#getAttendees().getAttendees() and is the only participant allowed to send updates for the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) | The [MailAddress](../../com.aspose.email/mailaddress) of the user who owns the task and assigns it. |

### setPercentComplete(float value) {#setPercentComplete-float-}
```
public final void setPercentComplete(float value)
```


Sets how much of the task is complete, in percent.

This value is independent of \#getStatus().getStatus(), so set both when the progress changes, for example 100 together with  TaskStatus.Complete .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | float | A value between 0 and 100, where 0 means that no work has been done and 100 that the task is finished. |

### setPriority(int value) {#setPriority-int-}
```
public final void setPriority(int value)
```


Sets the priority of the task.

The value is mapped to the numeric iCalendar PRIORITY property, where a low number means high priority.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [MailPriority](../../com.aspose.email/mailpriority) value; the default is  MailPriority.Normal . |

### setRecurrencePattern(RecurrencePattern value) {#setRecurrencePattern-com.aspose.email.RecurrencePattern-}
```
public final void setRecurrencePattern(RecurrencePattern value)
```


Gets or sets a recurrence information for a recurring task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [RecurrencePattern](../../com.aspose.email/recurrencepattern) |  |

### setRelatedTo(String value) {#setRelatedTo-java.lang.String-}
```
public final void setRelatedTo(String value)
```


Sets the unique identifier of a related calendar item (the iCalendar RELATED-TO property).

Use this property to link a task to the item it belongs to, for example the parent task of a subtask or the appointment the work was agreed at.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The \#getUniqueId().getUniqueId() of the related item, or  null  when the task stands on its own. |

### setReminderDate(Date value) {#setReminderDate-java.util.Date-}
```
public final void setReminderDate(Date value)
```


Gets or sets a task reminder date.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date |  |

### setSequenceId(int value) {#setSequenceId-int-}
```
public final void setSequenceId(int value)
```


Sets the revision sequence number of the task (the iCalendar SEQUENCE property).

Increase this number every time an updated task is sent out, so that recipients can tell which revision is the most recent one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The revision number of the task; the default is 0. |

### setStartDate(Date value) {#setStartDate-java.util.Date-}
```
public final void setStartDate(Date value)
```


Sets the start date of the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date and time when work on the task begins, written to the iCalendar DTSTART property. |

### setStatus(int value) {#setStatus-int-}
```
public void setStatus(int value)
```


Sets the status of the user's progress on the task.

Update \#getPercentComplete().getPercentComplete() together with the status to keep the two consistent.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [TaskStatus](../../com.aspose.email/taskstatus) value describing how far the work has got. |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public final void setSubject(String value)
```


Sets the subject of the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | A short description of the work to be done, written to the iCalendar SUMMARY property. |

### setTotalWork(int value) {#setTotalWork-int-}
```
public final void setTotalWork(int value)
```


Gets or sets a total amount of work that the user expects to work on a task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setUniqueId(String value) {#setUniqueId-java.lang.String-}
```
public final void setUniqueId(String value)
```


Sets the unique identifier of the task (the iCalendar UID property).

All copies of the same task share this identifier, which is how an update or a cancellation is matched to the task it refers to. Keep it unchanged when resending a task, and give a new task an identifier of its own.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | A globally unique identifier of the task. |

### setUniqueUri(String value) {#setUniqueUri-java.lang.String-}
```
public final void setUniqueUri(String value)
```


Gets or sets an unique uri of the task.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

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

