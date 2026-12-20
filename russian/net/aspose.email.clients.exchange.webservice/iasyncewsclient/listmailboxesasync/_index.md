---
title: "IAsyncEwsClient.ListMailboxesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Перечисляет почтовые ящики с SMTP‑адресами. Обратите внимание, что максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS."
type: docs
weight: 440
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmailboxesasync/
---
## IAsyncEwsClient.ListMailboxesAsync method

Список почтовых ящиков с SMTP-адресами. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS.

```csharp
public Task<MapiContactCollection> ListMailboxesAsync(string filter = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| фильтр | String | Строка фильтра |
| cancellationToken | CancellationToken | Токен отмены |

### Возвращаемое значение

Коллекция [`MapiContactCollection`](../../../aspose.email.mapi/mapicontactcollection/) представляет контактную информацию

### См. также

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


