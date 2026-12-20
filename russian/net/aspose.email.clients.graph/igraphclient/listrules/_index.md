---
title: "IGraphClient.ListRules"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClient. Получить все объекты messageRule, определённые для Inbox пользователя. Permissions: для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая то, как выбрать разрешения, см. Permissions. Delegated work or school account MailboxSettings.Read Delegated personal Microsoft account MailboxSettings.Read Application MailboxSettings.Read"
type: docs
weight: 490
url: /ru/net/aspose.email.clients.graph/igraphclient/listrules/
---
## IGraphClient.ListRules method

Получить все объекты messageRule, определённые для входящих пользователя. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.Read Делегированные (личная учетная запись Microsoft) MailboxSettings.Read Приложение MailboxSettings.Read

```csharp
public List<InboxRule> ListRules(ODataQueryBuilder queryBuilder = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryBuilder | ODataQueryBuilder | Необязательный построитель OData‑запросов для фильтрации правил. |

### Возвращаемое значение

Список правил входящих сообщений

### См. также

* class [InboxRule](../../../aspose.email.clients.exchange/inboxrule/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


