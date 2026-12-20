---
title: "Класс ActivityClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Activity.ActivityClient. Предоставляет доступ к MS Exchange Server Office365 с использованием REST API"
type: docs
weight: 950
url: /ru/net/aspose.email.clients.activity/activityclient/
---
## ActivityClient class

Обеспечивает доступ к MS Exchange Server (Office365) с использованием REST API.

```csharp
public abstract class ActivityClient : IActivityClient
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [MultipleServicesTokenProvider](../../aspose.email.clients.activity/activityclient/multipleservicestokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |
| virtual [Proxy](../../aspose.email.clients.activity/activityclient/proxy/) { get; set; } | Получает или задает данные для проксирования доступа к серверу Exchange. |
| virtual [ResourceId](../../aspose.email.clients.activity/activityclient/resourceid/) { get; set; } | Получает или задает идентификатор ресурса. Например, для пользователей это может быть имя пользователя (UPN) или идентификатор пользователя. |
| virtual [TenantId](../../aspose.email.clients.activity/activityclient/tenantid/) { get; set; } | Получает или задает идентификатор арендатора. |
| virtual [Timeout](../../aspose.email.clients.activity/activityclient/timeout/) { get; set; } | Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| virtual [TokenProvider](../../aspose.email.clients.activity/activityclient/tokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.activity/activityclient/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [FetchContent](../../aspose.email.clients.activity/activityclient/fetchcontent/)(string) |  |
| [ListContent](../../aspose.email.clients.activity/activityclient/listcontent/#listcontent)(string) |  |
| [ListContent](../../aspose.email.clients.activity/activityclient/listcontent/#listcontent_1)(string, DateTime?, DateTime?) |  |
| [ListFriendlyNames](../../aspose.email.clients.activity/activityclient/listfriendlynames/)() |  |
| [ListSubscriptions](../../aspose.email.clients.activity/activityclient/listsubscriptions/)() |  |
| [StartSubscription](../../aspose.email.clients.activity/activityclient/startsubscription/)(string, Webhook) |  |
| [StopSubscription](../../aspose.email.clients.activity/activityclient/stopsubscription/)(string) |  |
| static [GetClient](../../aspose.email.clients.activity/activityclient/getclient/#getclient)(IMultipleServicesTokenProvider, string) | Инициализирует новый экземпляр класса, основанного на `ActivityClient` |
| static [GetClient](../../aspose.email.clients.activity/activityclient/getclient/#getclient_1)(ITokenProvider, string) | Инициализирует новый экземпляр класса, основанного на `ActivityClient` |

### См. также

* interface [IActivityClient](../iactivityclient/)
* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


