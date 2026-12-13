---
title: TaskSaveOptions
second_title: Aspose.Email for Java API Reference
description: The base class for task save options use  or .
type: docs
weight: 712
url: /java/com.aspose.email/tasksaveoptions/
---

**Inheritance:**
java.lang.Object
```
public abstract class TaskSaveOptions
```

The base class for task save options; use [TaskIcsSaveOptions](../../com.aspose.email/taskicssaveoptions) or [TaskMsgSaveOptions](../../com.aspose.email/taskmsgsaveoptions).

This abstract class only carries the format a [Task](../../com.aspose.email/task) is saved to. Do not instantiate it directly; use one of the derived classes instead:

 *  [TaskIcsSaveOptions](../../com.aspose.email/taskicssaveoptions) for saving to iCalendar (ICS) format.
 *  [TaskMsgSaveOptions](../../com.aspose.email/taskmsgsaveoptions) for saving to Outlook message (MSG) format.

An instance of either class is accepted by [Task.save(String, TaskSaveOptions)](../../com.aspose.email/task\#save-String--TaskSaveOptions-) and [Task.save(OutputStream, TaskSaveOptions)](../../com.aspose.email/task\#save-OutputStream--TaskSaveOptions-).

```

 Task task = new Task();
 task.setSubject("Review documentation");

 // Use TaskIcsSaveOptions for ICS format
 task.save("task.ics", new TaskIcsSaveOptions());

 // Use TaskMsgSaveOptions for MSG format
 task.save("task.msg", new TaskMsgSaveOptions());
 
```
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

