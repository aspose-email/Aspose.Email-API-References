---
title: "IGmailClientAsync.ImportAppointmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步将约会导入指定的日历"
type: docs
weight: 330
url: /zh/net/aspose.email.clients.google/igmailclientasync/importappointmentasync/
---
## IGmailClientAsync.ImportAppointmentAsync method

异步将约会导入指定的日历。

```csharp
public Task<Appointment> ImportAppointmentAsync(string calendarId, Appointment appointment, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| 约会 | 约会 | 要导入的约会。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已导入的 [`Appointment`](../../../aspose.email.calendar/appointment/)。

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


