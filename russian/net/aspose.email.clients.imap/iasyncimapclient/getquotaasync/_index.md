---
title: "IAsyncImapClient.GetQuotaAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Получает информацию о квоте."
type: docs
weight: 190
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/getquotaasync/
---
## IAsyncImapClient.GetQuotaAsync method

Получает информацию о квоте

```csharp
public Task<ImapQuota[]> GetQuotaAsync(string quotaRootName, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| quotaRootName | String | имя корневой квоты |
| connection | IConnection | Подключение к серверу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Информация о квоте

### См. также

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


