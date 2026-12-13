---
title: TaskIcsSaveOptions
second_title: Aspose.Email for Java API Reference
description: Options for saving a task in iCalendar ICS format.
type: docs
weight: 707
url: /java/com.aspose.email/taskicssaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.TaskSaveOptions](../../com.aspose.email/tasksaveoptions)
```
public final class TaskIcsSaveOptions extends TaskSaveOptions
```

Options for saving a task in iCalendar (ICS) format.

Use this class when saving a [Task](../../com.aspose.email/task) to an iCalendar file. It inherits from [TaskSaveOptions](../../com.aspose.email/tasksaveoptions) and specifies the ICS format.

The ICS format stores the task as a VTODO component, so properties such as the subject, the start and due dates, the status and the percentage complete are preserved in a form that any iCalendar-aware application can read.

The class has no settings of its own beyond the inherited [TaskSaveOptions.getSaveFormat()](../../com.aspose.email/tasksaveoptions\#getSaveFormat--); pass a new instance wherever a [TaskSaveOptions](../../com.aspose.email/tasksaveoptions) is expected.

```

 Task task = new Task();
 task.setSubject("Review documentation");

 // Save task as ICS file
 task.save("task.ics", new TaskIcsSaveOptions());
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [TaskIcsSaveOptions()](#TaskIcsSaveOptions--) | Initializes a new instance of the [TaskIcsSaveOptions](../../com.aspose.email/taskicssaveoptions) class with default settings. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getSaveFormat()](#getSaveFormat--) | Gets the format to which the task will be saved. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TaskIcsSaveOptions() {#TaskIcsSaveOptions--}
```
public TaskIcsSaveOptions()
```


Initializes a new instance of the [TaskIcsSaveOptions](../../com.aspose.email/taskicssaveoptions) class with default settings.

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


Gets the format to which the task will be saved.

**Returns:**
int - A [TaskSaveFormat](../../com.aspose.email/tasksaveformat) value indicating the save format.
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

