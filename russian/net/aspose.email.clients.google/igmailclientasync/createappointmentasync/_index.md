---
title: "IGmailClientAsync.CreateAppointmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно создает встречу в указанном календаре"
type: docs
weight: 40
url: /ru/net/aspose.email.clients.google/igmailclientasync/createappointmentasync/
---
## IGmailClientAsync.CreateAppointmentAsync method

Асинхронно создает встречу в указанном календаре.

```csharp
public Task<Appointment> CreateAppointmentAsync(string calendarId, Appointment appointment, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| встреча | Встреча | Встреча для создания. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`Appointment`](../../../aspose.email.calendar/appointment/).

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


