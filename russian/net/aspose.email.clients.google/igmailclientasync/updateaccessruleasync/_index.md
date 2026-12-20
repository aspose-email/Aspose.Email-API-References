---
title: "IGmailClientAsync.UpdateAccessRuleAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно обновляет правило контроля доступа для календаря"
type: docs
weight: 420
url: /ru/net/aspose.email.clients.google/igmailclientasync/updateaccessruleasync/
---
## IGmailClientAsync.UpdateAccessRuleAsync method

Асинхронно обновляет правило контроля доступа для календаря.

```csharp
public Task<AccessControlRule> UpdateAccessRuleAsync(string calendarId, AccessControlRule role, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| role | AccessControlRule | Правило контроля доступа для обновления. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит обновлённый [`AccessControlRule`](../../accesscontrolrule/).

### См. также

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


