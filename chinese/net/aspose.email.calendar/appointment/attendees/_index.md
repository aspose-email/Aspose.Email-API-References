---
title: "Appointment.Attendees"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取或设置事件的与会者，但不包括位于 OptionalAttendees 中的可选与会者。"
type: docs
weight: 40
url: /zh/net/aspose.email.calendar/appointment/attendees/
---
## Appointment.Attendees property

获取或设置事件的与会者，除去可选的与会者，它们位于 `OptionalAttendees` 中。

```csharp
public MailAddressCollection Attendees { get; set; }
```

### Property Value

一个包含事件必需参与者的 [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/)。每个参与者都以 iCalendar ATTENDEE 属性的形式写入。

## 备注

与会者是由 [`RequestApointment`](../requestapointment/) 生成的会议请求的收件人。可选参与者则保存在 [`OptionalAttendees`](../optionalattendees/) 中。

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


