---
title: "IAsyncEwsClient.FetchAppointmentAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает указанную встречу с сервера"
type: docs
weight: 220
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchappointmentasync/
---
## IAsyncEwsClient.FetchAppointmentAsync method

Получить указанную встречу с сервера.

```csharp
public Task<Appointment> FetchAppointmentAsync(string appointmentUri, string folderUri, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| appointmentUri | String | URI встречи, которую нужно получить. |
| folderUri | String | URI родительской папки встреч. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Полученная [`Appointment`](../../../aspose.email.calendar/appointment/).

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* равно `null` или `empty`. |

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


