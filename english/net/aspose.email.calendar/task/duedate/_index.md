---
title: Task.DueDate
second_title: Aspose.Email for .NET API Reference
description: Task property. Gets or sets the date by which the user expects work on the task to be complete
type: docs
weight: 60
url: /net/aspose.email.calendar/task/duedate/
---
## Task.DueDate property

Gets or sets the date by which the user expects work on the task to be complete.

```csharp
public DateTime DueDate { get; set; }
```

### Property Value

The deadline of the task, written to the iCalendar DUE property.

## Remarks

The due date should not be earlier than [`StartDate`](../startdate/). Calendar applications typically show a task as overdue once this date has passed and [`Status`](../status/) is not `TaskStatus.Complete`.

### See Also

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


