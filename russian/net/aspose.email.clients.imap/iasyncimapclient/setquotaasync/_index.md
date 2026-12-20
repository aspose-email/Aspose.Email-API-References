---
title: "IAsyncImapClient.SetQuotaAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Устанавливает информацию о квоте."
type: docs
weight: 350
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/setquotaasync/
---
## IAsyncImapClient.SetQuotaAsync method

Устанавливает информацию о квоте

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, 
    int resourceLimit, IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| quotaRootName | String | имя корневой квоты |
| resourceName | Int32 | имя ресурса |
| resourceLimit | IConnection | лимит ресурса |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Информация о квоте

### См. также

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


