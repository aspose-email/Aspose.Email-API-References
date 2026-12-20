---
title: "IAsyncEwsClient.GetServerTimeZoneIdsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. GetServerTimeZoneIds возвращает информацию об идентификаторах часовых поясов, доступных на сервере Exchange"
type: docs
weight: 380
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getservertimezoneidsasync/
---
## IAsyncEwsClient.GetServerTimeZoneIdsAsync method

Метод GetServerTimeZoneIds возвращает информацию о идентификаторах часовых поясов, доступных на сервере Exchange.

```csharp
public Task<string[]> GetServerTimeZoneIdsAsync(IEnumerable<string> timeZoneIds, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeZoneIds | IEnumerable`1 | Идентификаторы часовых поясов для проверки их наличия на сервере. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает массив идентификаторов часовых поясов, доступных на сервере Exchange.

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


