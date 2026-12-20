---
title: "IAsyncEwsClient.GetContactsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Список контактов, находящихся в указанной папке на сервере"
type: docs
weight: 330
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getcontactsasync/
---
## IAsyncEwsClient.GetContactsAsync method

Выводит контакты, находящиеся в указанной папке на сервере

```csharp
public Task<Contact[]> GetContactsAsync(string folder, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.FetchPhoto, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | Папка, в которой искать контакты |
| options | ExchangeListContactsOptions | Перечисляет параметры списка контактов |
| cancellationToken | CancellationToken | Токен отмены |

### Возвращаемое значение

Массив прочитанных [`Contact`](../../../aspose.email.personalinfo/contact/), представляющих информацию о контакте

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


