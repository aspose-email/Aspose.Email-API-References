---
title: Task.PercentComplete
second_title: Aspose.Email for .NET API Reference
description: Task property. Gets or sets how much of the task is complete in percent
type: docs
weight: 110
url: /net/aspose.email.calendar/task/percentcomplete/
---
## Task.PercentComplete property

Gets or sets how much of the task is complete, in percent.

```csharp
public float PercentComplete { get; set; }
```

### Property Value

A value between 0 and 100, where 0 means that no work has been done and 100 that the task is finished.

## Remarks

This value is independent of [`Status`](../status/), so set both when the progress changes, for example 100 together with `TaskStatus.Complete`.

### See Also

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


