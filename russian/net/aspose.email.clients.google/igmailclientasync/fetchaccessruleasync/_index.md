---
title: "IGmailClientAsync.FetchAccessRuleAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает правило контроля доступа по его идентификатору из календаря"
type: docs
weight: 180
url: /ru/net/aspose.email.clients.google/igmailclientasync/fetchaccessruleasync/
---
## IGmailClientAsync.FetchAccessRuleAsync method

Асинхронно получает правило контроля доступа по его идентификатору из календаря.

```csharp
public Task<AccessControlRule> FetchAccessRuleAsync(string calendarId, string roleId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| roleId | String | Идентификатор правила контроля доступа. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит полученное [`AccessControlRule`](../../accesscontrolrule/).

### См. также

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


