---
title: "ImapClient.RestoreAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "ImapClient метод. Начинает восстанавливать папки imap из указанного персонального хранилища"
type: docs
weight: 1070
url: /ru/net/aspose.email.clients.imap/imapclient/restoreasync/
---
## RestoreAsync(PersonalStorage, RestoreSettings) {#restoreasync}

Начинает восстанавливать IMAP‑папки из указанного личного хранилища.

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | PersonalStorage | Персональное хранилище, содержащее резервные копии папок imap. |
| настройки | RestoreSettings | Настройки восстановления |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [RestoreSettings](../../restoresettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## RestoreAsync(PersonalStorage, RestoreSettings, CancellationToken) {#restoreasync_1}

Начинает восстанавливать IMAP‑папки из указанного личного хранилища.

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings, CancellationToken token)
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
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


