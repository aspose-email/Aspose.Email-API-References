---
title: "IGmailClientAsync.FetchAppointmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает встречу по её ID из указанного календаря."
type: docs
weight: 190
url: /ru/net/aspose.email.clients.google/igmailclientasync/fetchappointmentasync/
---
## IGmailClientAsync.FetchAppointmentAsync method

Асинхронно получает встречу по её идентификатору из указанного календаря.

```csharp
public Task<Appointment> FetchAppointmentAsync(string calendarId, string appointmentId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| appointmentId | String | ID встречи. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит полученную [`Appointment`](../../../aspose.email.calendar/appointment/).

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


