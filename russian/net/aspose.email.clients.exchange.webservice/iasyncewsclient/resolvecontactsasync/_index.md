---
title: "IAsyncEwsClient.ResolveContactsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Разрешает неоднозначные адреса электронной почты и отображаемые имена. Обратите внимание, что максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS"
type: docs
weight: 580
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/resolvecontactsasync/
---
## IAsyncEwsClient.ResolveContactsAsync method

Разрешает неоднозначные адреса электронной почты и отображаемые имена Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS.

```csharp
public Task<Contact[]> ResolveContactsAsync(string unresolvedEntry, 
    ExchangeListContactsOptions options = ExchangeListContactsOptions.None, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| unresolvedEntry | String | Имя контакта для разрешения |
| options | ExchangeListContactsOptions | Перечисляет параметры списка контактов |
| cancellationToken | CancellationToken | Токен отмены |

### Возвращаемое значение

Контакты, представляющие контактную информацию

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *unresolvedEntry* равно `null` или `empty` |

### См. также

* class [Contact](../../../aspose.email.personalinfo/contact/)
* enum [ExchangeListContactsOptions](../../exchangelistcontactsoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


