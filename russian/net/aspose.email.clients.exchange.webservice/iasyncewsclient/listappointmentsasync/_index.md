---
title: "IAsyncEwsClient.ListAppointmentsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает список встреч для указанной папки календаря"
type: docs
weight: 400
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsasync/
---
## IAsyncEwsClient.ListAppointmentsAsync method

Получает список встреч для указанной папки календаря

```csharp
public Task<Appointment[]> ListAppointmentsAsync(string folderUri, MailQuery query, bool recursive, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | Папка для поиска встреч. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска встреч. |
| рекурсивный | Boolean | Указывает, является ли листинг рекурсивным или нет. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает массив встреч

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


