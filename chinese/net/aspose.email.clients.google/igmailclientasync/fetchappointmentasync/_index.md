---
title: "IGmailClientAsync.FetchAppointmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步从指定日历中通过 ID 获取约会"
type: docs
weight: 190
url: /zh/net/aspose.email.clients.google/igmailclientasync/fetchappointmentasync/
---
## IGmailClientAsync.FetchAppointmentAsync method

异步从指定的日历中按 ID 获取约会。

```csharp
public Task<Appointment> FetchAppointmentAsync(string calendarId, string appointmentId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| appointmentId | 字符串 | 约会的 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含获取的 [`Appointment`](../../../aspose.email.calendar/appointment/)。

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


