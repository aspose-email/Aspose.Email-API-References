---
title: "IAsyncEwsClient.ListAppointmentsByPageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient метод. Получает страницу с встречами для указанной папки календаря"
type: docs
weight: 410
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsbypageasync/
---
## IAsyncEwsClient.ListAppointmentsByPageAsync method

Получает страницу с встречами для указанной папки календаря

```csharp
public Task<AppointmentPageInfo> ListAppointmentsByPageAsync(string folderUri, MailQuery query, 
    int itemsPerPage, int itemOffset, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | Папка для поиска встреч. |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет критерии поиска встреч. |
| itemsPerPage | Int32 | Количество элементов на странице. |
| itemOffset | Int32 | Смещение следующего элемента в представлении |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает страницу с встречами

### См. также

* class [AppointmentPageInfo](../../../aspose.email.clients.exchange/appointmentpageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


