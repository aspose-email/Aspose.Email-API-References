---
title: "IGmailClientAsync.ListAccessRulesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGmailClientAsync. Асинхронно получает все правила контроля доступа для календаря"
type: docs
weight: 340
url: /ru/net/aspose.email.clients.google/igmailclientasync/listaccessrulesasync/
---
## IGmailClientAsync.ListAccessRulesAsync method

Асинхронно извлекает все правила контроля доступа для календаря.

```csharp
public Task<AccessControlRule[]> ListAccessRulesAsync(string calendarId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | String | Идентификатор календаря. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит массив [`AccessControlRule`](../../accesscontrolrule/).

### См. также

* class [AccessControlRule](../../accesscontrolrule/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


