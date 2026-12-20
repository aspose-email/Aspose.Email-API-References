---
title: "IGmailClientAsync.CreateAppointmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步在指定的日历中创建约会。"
type: docs
weight: 40
url: /zh/net/aspose.email.clients.google/igmailclientasync/createappointmentasync/
---
## IGmailClientAsync.CreateAppointmentAsync method

异步在指定的日历中创建约会。

```csharp
public Task<Appointment> CreateAppointmentAsync(string calendarId, Appointment appointment, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| 约会 | 约会 | 要创建的约会。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`Appointment`](../../../aspose.email.calendar/appointment/)。

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


