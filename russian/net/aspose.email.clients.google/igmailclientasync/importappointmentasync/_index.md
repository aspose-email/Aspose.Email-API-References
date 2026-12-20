---
title: "IGmailClientAsync.ImportAppointmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно импортирует встречу в указанный календарь"
type: docs
weight: 330
url: /ru/net/aspose.email.clients.google/igmailclientasync/importappointmentasync/
---
## IGmailClientAsync.ImportAppointmentAsync method

Асинхронно импортирует встречу в указанный календарь.

```csharp
public Task<Appointment> ImportAppointmentAsync(string calendarId, Appointment appointment, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| встреча | Встреча | Встреча для импорта. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит импортированную [`Appointment`](../../../aspose.email.calendar/appointment/).

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


