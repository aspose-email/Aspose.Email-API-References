---
title: "IAsyncImapClient.GetMessageThreadsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Получает ветки сообщений."
type: docs
weight: 170
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/getmessagethreadsasync/
---
## IAsyncImapClient.GetMessageThreadsAsync method

Получить ветки сообщений.

```csharp
public Task<IEnumerable<MessageThreadResult>> GetMessageThreadsAsync(
    BaseSearchConditions conditions, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | BaseSearchConditions | Подключение к серверу |
| условия | IConnection | Условия ветки. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Потоки сообщений

### См. также

* class [MessageThreadResult](../../messagethreadresult/)
* class [BaseSearchConditions](../../basesearchconditions/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


