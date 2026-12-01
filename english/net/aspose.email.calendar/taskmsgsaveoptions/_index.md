---
title: Class TaskMsgSaveOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.TaskMsgSaveOptions class. Options for saving a task as an Outlook message MSG
type: docs
weight: 910
url: /net/aspose.email.calendar/taskmsgsaveoptions/
---
## TaskMsgSaveOptions class

Options for saving a task as an Outlook message (MSG).

```csharp
public sealed class TaskMsgSaveOptions : TaskSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [TaskMsgSaveOptions](taskmsgsaveoptions/)() | Initializes a new instance of the `TaskMsgSaveOptions` class with default settings. |

## Properties

| Name | Description |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | Gets the format to which the task will be saved. |

## Remarks

Use this class when saving a [`Task`](../task/) to an Outlook MSG file. It inherits from [`TaskSaveOptions`](../tasksaveoptions/) and specifies the MSG format.

This format preserves additional MAPI properties that are specific to Microsoft Outlook, so a task saved this way opens in Outlook with its reminder, owner and progress information intact.

The class has no settings of its own beyond the inherited [`SaveFormat`](../tasksaveoptions/saveformat/); pass a new instance wherever a [`TaskSaveOptions`](../tasksaveoptions/) is expected.

## Examples

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// Save task as MSG file
task.Save("task.msg", new TaskMsgSaveOptions());
```

### See Also

* class [TaskSaveOptions](../tasksaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


