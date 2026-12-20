---
title: "IAsyncPop3Client.GetMessageCountAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Получает количество сообщений"
type: docs
weight: 80
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/getmessagecountasync/
---
## IAsyncPop3Client.GetMessageCountAsync method

Получает количество сообщений

```csharp
public Task<int> GetMessageCountAsync(bool closeTransaction = false, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Boolean | Подключение к серверу |
| closeTransaction | IConnection | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Количество сообщений

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


