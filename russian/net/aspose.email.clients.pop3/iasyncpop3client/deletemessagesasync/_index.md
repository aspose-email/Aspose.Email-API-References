---
title: "IAsyncPop3Client.DeleteMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Удаляет все сообщения"
type: docs
weight: 30
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/deletemessagesasync/
---
## IAsyncPop3Client.DeleteMessagesAsync method

Удаляет все сообщения

```csharp
public Task DeleteMessagesAsync(IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | IConnection | Подключение к серверу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

## Замечания

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


