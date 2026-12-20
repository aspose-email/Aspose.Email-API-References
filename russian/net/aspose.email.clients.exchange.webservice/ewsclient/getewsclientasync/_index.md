---
title: "EWSClient.GetEwsClientAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод EWSClient. Инициализирует новый экземпляр класса, основанного на EWSClient"
type: docs
weight: 20
url: /ru/net/aspose.email.clients.exchange.webservice/ewsclient/getewsclientasync/
---
## EWSClient.GetEwsClientAsync method

Инициализирует новый экземпляр класса, основанного на [`EWSClient`](../)

```csharp
public static Task<IAsyncEwsClient> GetEwsClientAsync(string mailboxUri, ICredentials credentials, 
    WebProxy proxy = null, CancellationToken cancellationToken = default, 
    Dictionary<string, string> headers = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxUri | String | URI почтового ящика |
| credentials | ICredentials | Содержит учетные данные для аутентификации. |
| прокси | WebProxy | Содержит настройки HTTP‑прокси |
| cancellationToken | CancellationToken | Токен отмены |
| заголовки | Dictionary`2 | Дополнительные заголовки для клиента. |

### Возвращаемое значение

Экземпляр класса, основанного на классе [`EWSClient`](../).

### См. также

* interface [IAsyncEwsClient](../../iasyncewsclient/)
* class [EWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../ewsclient/)
* assembly [Aspose.Email](../../../)


