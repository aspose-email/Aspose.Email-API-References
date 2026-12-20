---
title: "Appointment.ToMailMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。创建一封电子邮件，将此预约作为会议请求、更新或取消的邮件发送。"
type: docs
weight: 400
url: /zh/net/aspose.email.calendar/appointment/tomailmessage/
---
## ToMailMessage(AppointmentAction, int) {#tomailmessage_2}

创建一封将此预约作为会议请求、更新或取消的电子邮件。

```csharp
public MailMessage ToMailMessage(AppointmentAction action, int seqId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 操作 | AppointmentAction | 指示该邮件是请求、更新还是取消会议。 |
| seqId | Int32 | 序列号（iCalendar SEQUENCE 属性）：事件在一系列更新中的修订版本。 |

### 返回值

一个 [`MailMessage`](../../../aspose.email/mailmessage/)，将事件作为 text/calendar 替代视图携带。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [AppointmentAction](../../appointmentaction/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## ToMailMessage(AppointmentAction) {#tomailmessage_1}

创建一封将此预约作为会议请求、更新或取消的电子邮件。

```csharp
public MailMessage ToMailMessage(AppointmentAction action)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 操作 | AppointmentAction | 指示该邮件是请求、更新还是取消会议。 |

### 返回值

一个 [`MailMessage`](../../../aspose.email/mailmessage/)，将事件作为 text/calendar 替代视图携带。

## 备注

请求时序列号为 0，更新时为 1，取消时为 2。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [AppointmentAction](../../appointmentaction/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## ToMailMessage() {#tomailmessage}

创建一封将此预约作为会议请求的电子邮件。

```csharp
public MailMessage ToMailMessage()
```

### 返回值

一个 [`MailMessage`](../../../aspose.email/mailmessage/)，将事件作为 text/calendar 替代视图携带。

## 备注

METHOD 取自 `MethodType`，如果为 `AppointmentMethodType.None` 则为 REQUEST；序列号为 0。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


