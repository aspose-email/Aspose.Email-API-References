---
title: "IAsyncEwsClient.ResolveMapiContactsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Разрешает неоднозначные адреса электронной почты и отображаемые имена. Обратите внимание, что максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS"
type: docs
weight: 590
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/resolvemapicontactsasync/
---
## IAsyncEwsClient.ResolveMapiContactsAsync method

Разрешает неоднозначные адреса электронной почты и отображаемые имена Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS.

```csharp
public Task<MapiContactCollection> ResolveMapiContactsAsync(string unresolvedEntry, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | String | Имя контакта для разрешения |
| cancellationToken | CancellationToken | Токен отмены |

### Возвращаемое значение

Коллекция [`MapiContactCollection`](../../../aspose.email.mapi/mapicontactcollection/), представляющая информацию о контактах

### См. также

* class [MapiContactCollection](../../../aspose.email.mapi/mapicontactcollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


