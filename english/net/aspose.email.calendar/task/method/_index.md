---
title: Task.Method
second_title: Aspose.Email for .NET API Reference
description: Task property. Gets or sets the iTIP method of the task such as a request or a publication
type: docs
weight: 90
url: /net/aspose.email.calendar/task/method/
---
## Task.Method property

Gets or sets the iTIP method of the task, such as a request or a publication.

```csharp
public TIPMethod Method { get; set; }
```

### Property Value

A [`TIPMethod`](../../tipmethod/) value; the default is `TIPMethod.None`.

## Remarks

The method tells the recipient what to do with the task: `TIPMethod.Request` assigns it, `TIPMethod.Reply` answers an assignment and `TIPMethod.Cancel` withdraws it. When the value is `TIPMethod.None`, saving the task writes PUBLISH as the iCalendar METHOD.

### See Also

* enum [TIPMethod](../../tipmethod/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


