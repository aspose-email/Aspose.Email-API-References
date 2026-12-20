---
title: "IAsyncEwsClient.CreateAppointmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Создаёт встречу"
type: docs
weight: 90
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createappointmentasync/
---
## IAsyncEwsClient.CreateAppointmentAsync method

Создает встречу.

```csharp
public Task<string> CreateAppointmentAsync(Appointment appointment, string folderUri = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| встреча | Встреча | Календарная встреча. |
| folderUri | String | URI родительской папки встреч. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает UID встречи

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


