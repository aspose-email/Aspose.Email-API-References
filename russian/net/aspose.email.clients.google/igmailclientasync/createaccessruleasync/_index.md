---
title: "IGmailClientAsync.CreateAccessRuleAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно создает правило контроля доступа для календаря"
type: docs
weight: 30
url: /ru/net/aspose.email.clients.google/igmailclientasync/createaccessruleasync/
---
## IGmailClientAsync.CreateAccessRuleAsync method

Асинхронно создает правило контроля доступа для календаря.

```csharp
public Task<AccessControlRule> CreateAccessRuleAsync(string calendarId, AccessControlRule role, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| role | AccessControlRule | Правило контроля доступа для создания. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданное [`AccessControlRule`](../../accesscontrolrule/).

### См. также

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


