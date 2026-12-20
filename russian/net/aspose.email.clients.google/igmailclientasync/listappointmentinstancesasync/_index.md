---
title: "IGmailClientAsync.ListAppointmentInstancesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает все экземпляры повторяющейся встречи"
type: docs
weight: 350
url: /ru/net/aspose.email.clients.google/igmailclientasync/listappointmentinstancesasync/
---
## IGmailClientAsync.ListAppointmentInstancesAsync method

Асинхронно извлекает все экземпляры повторяющейся встречи.

```csharp
public Task<Appointment[]> ListAppointmentInstancesAsync(string calendarId, string appointmentId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| appointmentId | String | ID встречи. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит массив [`Appointment`](../../../aspose.email.calendar/appointment/).

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


