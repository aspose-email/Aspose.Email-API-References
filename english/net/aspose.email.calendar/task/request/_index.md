---
title: Task.Request
second_title: Aspose.Email for .NET API Reference
description: Task method. Creates a task request to send by email
type: docs
weight: 200
url: /net/aspose.email.calendar/task/request/
---
## Task.Request method

Creates a task request to send by email.

```csharp
public AlternateView Request()
```

### Return Value

An [`AlternateView`](../../../aspose.email/alternateview/) with the iCalendar data (text/calendar) to add to a [`MailMessage`](../../../aspose.email/mailmessage/).

## Remarks

The METHOD is PUBLISH when `Method` is `TIPMethod.Publish`, and REQUEST otherwise.

## Examples

[C#]

```csharp
var task = new Task { Subject = "Review the API documentation" };
task.Organizer = new MailAddress("organizer@domain.com");
task.Attendees = new MailAddressCollection();
task.Attendees.Add(new MailAddress("assignee@domain.com"));

var message = new MailMessage("organizer@domain.com", "assignee@domain.com");
message.Subject = task.Subject;
message.AlternateViews.Add(task.Request());
```

### See Also

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


