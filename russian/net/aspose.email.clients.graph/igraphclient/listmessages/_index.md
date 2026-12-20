---
title: "IGraphClient.ListMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClient. Вывести список MessageInfo из родительской папки"
type: docs
weight: 460
url: /ru/net/aspose.email.clients.graph/igraphclient/listmessages/
---
## ListMessages(string, ODataQueryBuilder) {#listmessages_1}

Вывести список MessageInfo из родительской папки.

```csharp
public MessageInfoCollection ListMessages(string id, ODataQueryBuilder queryBuilder = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор родительской папки |
| queryBuilder | ODataQueryBuilder | Необязательный конструктор OData‑запросов для фильтрации сообщений. |

### Возвращаемое значение

Возвращает список MessageInfo папки

### См. также

* class [MessageInfoCollection](../../messageinfocollection/)
* class [ODataQueryBuilder](../../odataquerybuilder/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessages(string, PageInfo, MailQuery) {#listmessages}

Вывести список MessageInfo из родительской папки.

```csharp
public GraphMessagePageInfo ListMessages(string id, PageInfo page, MailQuery query)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор родительской папки |
| страница | PageInfo | Информация о странице |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) который представляет поисковый запрос |

### Возвращаемое значение

Возвращает список MessageInfo папки

### См. также

* class [GraphMessagePageInfo](../../graphmessagepageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


