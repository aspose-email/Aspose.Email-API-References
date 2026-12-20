---
title: "IAsyncImapClient.GetQuotaRootAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Получает информацию о корневой квоте для почтового ящика"
type: docs
weight: 200
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/getquotarootasync/
---
## IAsyncImapClient.GetQuotaRootAsync method

Получает информацию о корневой квоте почтового ящика

```csharp
public Task<ImapQuotaRoot[]> GetQuotaRootAsync(string mailboxName, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| mailboxName | IConnection | имя почтового ящика |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Информация о корневой квоте для почтового ящика

### См. также

* class [ImapQuotaRoot](../../imapquotaroot/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


