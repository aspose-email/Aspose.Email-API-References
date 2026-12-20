---
title: "IAsyncImapClient.RestoreAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Начинает восстанавливать IMAP‑папки из указанного личного хранилища."
type: docs
weight: 320
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/restoreasync/
---
## IAsyncImapClient.RestoreAsync method

Начинает восстанавливать IMAP‑папки из указанного личного хранилища.

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | PersonalStorage | Персональное хранилище, содержащее резервные копии папок imap. |
| настройки | RestoreSettings | Настройки восстановления |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [RestoreSettings](../../restoresettings/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


