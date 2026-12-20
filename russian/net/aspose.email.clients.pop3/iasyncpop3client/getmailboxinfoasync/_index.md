---
title: "IAsyncPop3Client.GetMailboxInfoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Получает информацию о статусе почтового ящика"
type: docs
weight: 60
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/getmailboxinfoasync/
---
## IAsyncPop3Client.GetMailboxInfoAsync method

Получает информацию о состоянии почтового ящика

```csharp
public Task<Pop3MailboxInfo> GetMailboxInfoAsync(bool closeTransaction = false, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Boolean | Подключение к серверу |
| closeTransaction | IConnection | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Информация о почтовом ящике.

### См. также

* class [Pop3MailboxInfo](../../pop3mailboxinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


