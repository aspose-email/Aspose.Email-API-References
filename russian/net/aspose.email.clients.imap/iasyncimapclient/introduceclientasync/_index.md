---
title: "IAsyncImapClient.IntroduceClientAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Представляет информацию о клиенте серверу"
type: docs
weight: 210
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/introduceclientasync/
---
## IAsyncImapClient.IntroduceClientAsync method

Представляет информацию о клиенте серверу.

```csharp
public Task<ImapIdentificationInfo> IntroduceClientAsync(
    ImapIdentificationInfo clientIdentificationInfo, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | ImapIdentificationInfo | Подключение к серверу |
| clientIdentificationInfo | IConnection | Информация об идентификации клиента |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает информацию об идентификации сервера

### См. также

* class [ImapIdentificationInfo](../../imapidentificationinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


