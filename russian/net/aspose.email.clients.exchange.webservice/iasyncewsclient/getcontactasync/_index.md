---
title: "IAsyncEwsClient.GetContactAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает информацию о контакте согласно указанному идентификатору"
type: docs
weight: 320
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactasync/
---
## IAsyncEwsClient.GetContactAsync method

Получает информацию о контакте согласно указанному идентификатору.

```csharp
public Task<Contact> GetContactAsync(string contactId, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.FetchPhoto, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| contactId | String | Идентификатор контакта. |
| options | ExchangeListContactsOptions | Настройки для получения контакта. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Информация о контакте

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


