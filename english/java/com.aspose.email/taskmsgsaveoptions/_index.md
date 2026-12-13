---
title: TaskMsgSaveOptions
second_title: Aspose.Email for Java API Reference
description: Options for saving a task as an Outlook message MSG.
type: docs
weight: 708
url: /java/com.aspose.email/taskmsgsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.TaskSaveOptions](../../com.aspose.email/tasksaveoptions)
```
public final class TaskMsgSaveOptions extends TaskSaveOptions
```

Options for saving a task as an Outlook message (MSG).

Use this class when saving a [Task](../../com.aspose.email/task) to an Outlook MSG file. It inherits from [TaskSaveOptions](../../com.aspose.email/tasksaveoptions) and specifies the MSG format.

This format preserves additional MAPI properties that are specific to Microsoft Outlook, so a task saved this way opens in Outlook with its reminder, owner and progress information intact.

The class has no settings of its own beyond the inherited [TaskSaveOptions.getSaveFormat()](../../com.aspose.email/tasksaveoptions\#getSaveFormat--); pass a new instance wherever a [TaskSaveOptions](../../com.aspose.email/tasksaveoptions) is expected.

```

 Task task = new Task();
 task.setSubject("Review documentation");

 // Save task as MSG file
 task.save("task.msg", new TaskMsgSaveOptions());
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [TaskMsgSaveOptions()](#TaskMsgSaveOptions--) | Initializes a new instance of the [TaskMsgSaveOptions](../../com.aspose.email/taskmsgsaveoptions) class with default settings. |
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
### TaskMsgSaveOptions() {#TaskMsgSaveOptions--}
```
public TaskMsgSaveOptions()
```


Initializes a new instance of the [TaskMsgSaveOptions](../../com.aspose.email/taskmsgsaveoptions) class with default settings.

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

