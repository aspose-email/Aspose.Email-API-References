---
title: Task.Attendees
second_title: Aspose.Email for .NET API Reference
description: Task property. Gets or sets the attendees assignees of the task
type: docs
weight: 40
url: /net/aspose.email.calendar/task/attendees/
---
## Task.Attendees property

Gets or sets the attendees (assignees) of the task.

```csharp
public MailAddressCollection Attendees { get; set; }
```

### Property Value

A [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/) with the users the task is assigned to.

## Remarks

Each attendee is written as an iCalendar ATTENDEE property. A task that is assigned to someone should also have an [`Organizer`](../organizer/) and a [`Method`](../method/) of `TIPMethod.Request`.

### See Also

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


