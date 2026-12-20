---
title: "IAsyncPop3Client.ListMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Перечисляет сообщения"
type: docs
weight: 130
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/listmessagesasync/
---
## IAsyncPop3Client.ListMessagesAsync method

Перечисляет сообщения.

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(
    Pop3ListFields fields = Pop3ListFields.Main, bool closeTransaction = false, 
    MailQuery query = null, IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Pop3ListFields | Подключение к серверу |
| поля | Boolean | Поля, которые мы хотим получить |
| closeTransaction | MailQuery | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | IConnection | Объект [`MailQuery`](../../../aspose.email.tools.search/mailquery/). |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


