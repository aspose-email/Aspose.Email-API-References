---
title: "IGmailClientAsync.ListAppointmentsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步检索指定日历中的所有约会"
type: docs
weight: 360
url: /zh/net/aspose.email.clients.google/igmailclientasync/listappointmentsasync/
---
## IGmailClientAsync.ListAppointmentsAsync method

异步从指定的日历检索所有约会。

```csharp
public Task<Appointment[]> ListAppointmentsAsync(string calendarId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | 字符串 | 日历的 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含一个[`Appointment`](../../../aspose.email.calendar/appointment/)数组。

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


