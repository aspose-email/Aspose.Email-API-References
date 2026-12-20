---
title: "Appointment.CancelAppointment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。创建此会议的取消 iCalendar METHODCANCEL，以发送给与会者"
type: docs
weight: 330
url: /zh/net/aspose.email.calendar/appointment/cancelappointment/
---
## CancelAppointment() {#cancelappointment}

创建此会议的取消（iCalendar METHOD:CANCEL），以发送给与会者。

```csharp
public AlternateView CancelAppointment()
```

### 返回值

一个带有 iCalendar 数据 (text/calendar) 的 [`AlternateView`](../../../aspose.email/alternateview/)，用于添加到 [`MailMessage`](../../../aspose.email/mailmessage/)。

## 备注

该取消的序列号为 2。使用带序列号的重载可显式设置它。

### 另请参见

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## CancelAppointment(int) {#cancelappointment_1}

创建此会议的取消（iCalendar METHOD:CANCEL），并使用指定的序列号。

```csharp
public AlternateView CancelAppointment(int seqId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| seqId | Int32 | 要写入的序列号（iCalendar SEQUENCE 属性）。 |

### 返回值

一个带有 iCalendar 数据 (text/calendar) 的 [`AlternateView`](../../../aspose.email/alternateview/)，用于添加到 [`MailMessage`](../../../aspose.email/mailmessage/)。

### 另请参见

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


