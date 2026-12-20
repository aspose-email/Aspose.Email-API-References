---
title: "Task.Attendees"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Task 属性。获取或设置任务的与会者受让人。"
type: docs
weight: 40
url: /zh/net/aspose.email.calendar/task/attendees/
---
## Task.Attendees property

获取或设置任务的与会者（受让人）。

```csharp
public MailAddressCollection Attendees { get; set; }
```

### Property Value

一个包含任务分配给的用户的 [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/)。

## 备注

每个与会者都写为 iCalendar ATTENDEE 属性。分配给某人的任务还应具有 [`Organizer`](../organizer/) 和 [`Method`](../method/) 为 `TIPMethod.Request` 的属性。

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


