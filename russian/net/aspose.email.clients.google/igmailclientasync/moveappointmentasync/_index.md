---
title: "IGmailClientAsync.MoveAppointmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно перемещает встречу в другой календарь."
type: docs
weight: 400
url: /ru/net/aspose.email.clients.google/igmailclientasync/moveappointmentasync/
---
## MoveAppointmentAsync(string, string, string, CancellationToken) {#moveappointmentasync_1}

Асинхронно перемещает встречу в другой календарь.

```csharp
public Task<Appointment> MoveAppointmentAsync(string sourceCalendarId, 
    string destinationCalendarId, string appointmentId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceCalendarId | String | Идентификатор исходного календаря. |
| destinationCalendarId | String | Идентификатор целевого календаря. |
| appointmentId | String | ID встречи. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит перемещённую [`Appointment`](../../../aspose.email.calendar/appointment/).

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## MoveAppointmentAsync(string, string, string, bool, CancellationToken) {#moveappointmentasync}

Асинхронно перемещает встречу в другой календарь с опцией уведомления.

```csharp
public Task<Appointment> MoveAppointmentAsync(string sourceCalendarId, 
    string destinationCalendarId, string appointmentId, bool sendNotifications, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceCalendarId | String | Идентификатор исходного календаря. |
| destinationCalendarId | String | Идентификатор целевого календаря. |
| appointmentId | String | ID встречи. |
| sendNotifications | Boolean | Нужно ли отправлять уведомления. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит перемещённую [`Appointment`](../../../aspose.email.calendar/appointment/).

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


