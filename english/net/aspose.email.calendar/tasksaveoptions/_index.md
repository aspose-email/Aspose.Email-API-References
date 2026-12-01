---
title: Class TaskSaveOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.TaskSaveOptions class. The base class for task save options use TaskIcsSaveOptions or TaskMsgSaveOptions
type: docs
weight: 920
url: /net/aspose.email.calendar/tasksaveoptions/
---
## TaskSaveOptions class

The base class for task save options; use [`TaskIcsSaveOptions`](../taskicssaveoptions/) or [`TaskMsgSaveOptions`](../taskmsgsaveoptions/).

```csharp
public abstract class TaskSaveOptions
```

## Properties

| Name | Description |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | Gets the format to which the task will be saved. |

## Remarks

This abstract class only carries the format a [`Task`](../task/) is saved to. Do not instantiate it directly; use one of the derived classes instead:

* [`TaskIcsSaveOptions`](../taskicssaveoptions/) for saving to iCalendar (ICS) format.
* [`TaskMsgSaveOptions`](../taskmsgsaveoptions/) for saving to Outlook message (MSG) format.

An instance of either class is accepted by [`Save`](../task/save/) and [`Save`](../task/save/).

## Examples

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// Use TaskIcsSaveOptions for ICS format
task.Save("task.ics", new TaskIcsSaveOptions());

// Use TaskMsgSaveOptions for MSG format
task.Save("task.msg", new TaskMsgSaveOptions());
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


