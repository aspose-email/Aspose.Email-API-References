---
title: "IAsyncImapClient.SortMessageThreadsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Сортирует ветки сообщений."
type: docs
weight: 360
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/sortmessagethreadsasync/
---
## IAsyncImapClient.SortMessageThreadsAsync method

Сортирует ветки сообщений.

```csharp
public Task<List<MessageThreadResult>> SortMessageThreadsAsync(SortConditions conditions, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | SortConditions | Подключение к серверу |
| условия | IConnection | Условия ветки. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Потоки сообщений

### См. также

* class [MessageThreadResult](../../messagethreadresult/)
* class [SortConditions](../../sortconditions/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


