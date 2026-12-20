---
title: "IAsyncEwsClient.RestoreAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Восстанавливает указанные папки Exchange из заданного личного хранилища"
type: docs
weight: 600
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/restoreasync/
---
## IAsyncEwsClient.RestoreAsync method

Восстанавливает указанные папки Exchange из данного личного хранилища.

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | PersonalStorage | Личное хранилище, содержащее резервные копии папок Exchange. |
| настройки | RestoreSettings | Настройки восстановления. |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *pst* равен `null`. |

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [RestoreSettings](../../restoresettings/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


