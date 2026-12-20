---
title: "Appointment.RequestApointment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。使用指定的 iCalendar METHOD 为此约会创建会议请求。"
type: docs
weight: 360
url: /zh/net/aspose.email.calendar/appointment/requestapointment/
---
## RequestApointment(AppointmentMethodType) {#requestapointment_1}

为此预约创建带有指定 iCalendar METHOD 的会议请求。

```csharp
public AlternateView RequestApointment(AppointmentMethodType methodType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| methodType | AppointmentMethodType | 要使用的 iCalendar METHOD，例如 `AppointmentMethodType.Request`。 |

### 返回值

一个带有 iCalendar 数据 (text/calendar) 的 [`AlternateView`](../../../aspose.email/alternateview/)，用于添加到 [`MailMessage`](../../../aspose.email/mailmessage/)。

### 另请参见

* class [AlternateView](../../../aspose.email/alternateview/)
* enum [AppointmentMethodType](../../appointmentmethodtype/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## RequestApointment() {#requestapointment}

为此约会创建会议请求，METHOD 在 `MethodType` 中设置，序列号为 0。

```csharp
public AlternateView RequestApointment()
```

### 返回值

一个带有 iCalendar 数据 (text/calendar) 的 [`AlternateView`](../../../aspose.email/alternateview/)，用于添加到 [`MailMessage`](../../../aspose.email/mailmessage/)。

### 另请参见

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## RequestApointment(int) {#requestapointment_2}

为此预约创建带有指定序列号的会议请求。

```csharp
public AlternateView RequestApointment(int seqId)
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


