---
title: "IGmailClientAsync.MoveAppointmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步将约会移动到另一个日历。"
type: docs
weight: 400
url: /zh/net/aspose.email.clients.google/igmailclientasync/moveappointmentasync/
---
## MoveAppointmentAsync(string, string, string, CancellationToken) {#moveappointmentasync_1}

异步将约会移动到另一个日历。

```csharp
public Task<Appointment> MoveAppointmentAsync(string sourceCalendarId, 
    string destinationCalendarId, string appointmentId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceCalendarId | 字符串 | 源日历的 ID。 |
| destinationCalendarId | 字符串 | 目标日历的 ID。 |
| appointmentId | 字符串 | 约会的 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已移动的[`Appointment`](../../../aspose.email.calendar/appointment/)。

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## MoveAppointmentAsync(string, string, string, bool, CancellationToken) {#moveappointmentasync}

异步将约会移动到另一个日历并带有通知选项。

```csharp
public Task<Appointment> MoveAppointmentAsync(string sourceCalendarId, 
    string destinationCalendarId, string appointmentId, bool sendNotifications, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceCalendarId | 字符串 | 源日历的 ID。 |
| destinationCalendarId | 字符串 | 目标日历的 ID。 |
| appointmentId | 字符串 | 约会的 ID。 |
| sendNotifications | 布尔 | 是否发送通知。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已移动的[`Appointment`](../../../aspose.email.calendar/appointment/)。

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


