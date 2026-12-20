---
title: "IGmailClientAsync.CreateCalendarAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно создаёт календарь."
type: docs
weight: 50
url: /ru/net/aspose.email.clients.google/igmailclientasync/createcalendarasync/
---
## CreateCalendarAsync(Calendar, CancellationToken) {#createcalendarasync}

Асинхронно создает календарь.

```csharp
public Task<Calendar> CreateCalendarAsync(Calendar calendar, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| календарь | Calendar | Календарь для создания. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданный [`Calendar`](../../calendar/).

### См. также

* class [Calendar](../../calendar/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateCalendarAsync(Calendar, bool, CancellationToken) {#createcalendarasync_1}

Асинхронно создает календарь и, при желании, расширенный календарь.

```csharp
public Task<string> CreateCalendarAsync(Calendar calendar, bool useColorRgbFormat, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| календарь | Calendar | Календарь для создания. |
| useColorRgbFormat | Boolean | Нужно ли использовать формат цвета RGB для расширенного календаря. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит идентификатор созданного календаря.

### См. также

* class [Calendar](../../calendar/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


