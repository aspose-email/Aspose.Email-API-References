---
title: "IGmailClientAsync.ListCalendarsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает список календарей пользователя"
type: docs
weight: 370
url: /ru/net/aspose.email.clients.google/igmailclientasync/listcalendarsasync/
---
## ListCalendarsAsync(CancellationToken) {#listcalendarsasync_1}

Асинхронно извлекает список календарей пользователя.

```csharp
public Task<ExtendedCalendar[]> ListCalendarsAsync(CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит массив [`ExtendedCalendar`](../../extendedcalendar/).

### См. также

* class [ExtendedCalendar](../../extendedcalendar/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## ListCalendarsAsync(AccessRole, bool, CancellationToken) {#listcalendarsasync}

Асинхронно извлекает список календарей пользователя.

```csharp
public Task<ExtendedCalendar[]> ListCalendarsAsync(AccessRole minAccessRole, bool showHidden, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| minAccessRole | AccessRole | Минимальная требуемая роль доступа. |
| showHidden | Boolean | Определяет, включать ли скрытые календари. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит массив [`ExtendedCalendar`](../../extendedcalendar/).

### См. также

* class [ExtendedCalendar](../../extendedcalendar/)
* enum [AccessRole](../../accessrole/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


