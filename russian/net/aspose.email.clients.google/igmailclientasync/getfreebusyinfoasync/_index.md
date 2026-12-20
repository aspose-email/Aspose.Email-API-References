---
title: "IGmailClientAsync.GetFreebusyInfoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает информацию о занятости/свободном времени для указанного запроса."
type: docs
weight: 300
url: /ru/net/aspose.email.clients.google/igmailclientasync/getfreebusyinfoasync/
---
## IGmailClientAsync.GetFreebusyInfoAsync method

Асинхронно извлекает информацию о занятости/свободном времени для указанного запроса.

```csharp
public Task<FreebusyResponse> GetFreebusyInfoAsync(FreebusyQuery query, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| запрос | FreebusyQuery | Запрос свободен/занят. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит [`FreebusyResponse`](../../freebusyresponse/).

### См. также

* class [FreebusyResponse](../../freebusyresponse/)
* class [FreebusyQuery](../../freebusyquery/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


