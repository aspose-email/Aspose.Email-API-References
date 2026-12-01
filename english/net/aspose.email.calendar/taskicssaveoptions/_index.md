---
title: Class TaskIcsSaveOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.TaskIcsSaveOptions class. Options for saving a task in iCalendar ICS format
type: docs
weight: 900
url: /net/aspose.email.calendar/taskicssaveoptions/
---
## TaskIcsSaveOptions class

Options for saving a task in iCalendar (ICS) format.

```csharp
public sealed class TaskIcsSaveOptions : TaskSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [TaskIcsSaveOptions](taskicssaveoptions/)() | Initializes a new instance of the `TaskIcsSaveOptions` class with default settings. |

## Properties

| Name | Description |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | Gets the format to which the task will be saved. |

## Remarks

Use this class when saving a [`Task`](../task/) to an iCalendar file. It inherits from [`TaskSaveOptions`](../tasksaveoptions/) and specifies the ICS format.

The ICS format stores the task as a VTODO component, so properties such as the subject, the start and due dates, the status and the percentage complete are preserved in a form that any iCalendar-aware application can read.

The class has no settings of its own beyond the inherited [`SaveFormat`](../tasksaveoptions/saveformat/); pass a new instance wherever a [`TaskSaveOptions`](../tasksaveoptions/) is expected.

## Examples

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// Save task as ICS file
task.Save("task.ics", new TaskIcsSaveOptions());
```

### See Also

* class [TaskSaveOptions](../tasksaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


