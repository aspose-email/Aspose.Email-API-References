---
title: "IAsyncPop3Client.GetMessageUniqueIdAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Получает уникальный идентификатор сообщения"
type: docs
weight: 120
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/getmessageuniqueidasync/
---
## IAsyncPop3Client.GetMessageUniqueIdAsync method

Получает уникальный идентификатор сообщения

```csharp
public Task<string> GetMessageUniqueIdAsync(int sequenceNumber, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | IConnection | Последовательный номер сообщения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Уникальный идентификатор сообщения.

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


