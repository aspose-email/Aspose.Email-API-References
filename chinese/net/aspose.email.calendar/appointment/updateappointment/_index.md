---
title: "Appointment.UpdateAppointment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。创建此会议的更新，以发送给与会者"
type: docs
weight: 420
url: /zh/net/aspose.email.calendar/appointment/updateappointment/
---
## UpdateAppointment() {#updateappointment}

创建此会议的更新以发送给与会者。

```csharp
public AlternateView UpdateAppointment()
```

### 返回值

一个带有 iCalendar 数据 (text/calendar) 的 [`AlternateView`](../../../aspose.email/alternateview/)，用于添加到 [`MailMessage`](../../../aspose.email/mailmessage/)。

## 备注

该更新的序列号为 1。使用带序列号的重载可显式设置它。

### 另请参见

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## UpdateAppointment(int) {#updateappointment_1}

使用指定的序列号创建此会议的更新。

```csharp
public AlternateView UpdateAppointment(int seqId)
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


