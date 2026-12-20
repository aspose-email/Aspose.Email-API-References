---
title: "Класс GraphClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Graph.GraphClient. Обеспечивает доступ к MS Graph с помощью REST API."
type: docs
weight: 14620
url: /ru/net/aspose.email.clients.graph/graphclient/
---
## GraphClient class

Содержит информацию о полученной странице при использовании методов постраничного вывода.

```csharp
public abstract class GraphClient : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [EndPoint](../../aspose.email.clients.graph/graphclient/endpoint/) { get; set; } | Получает или задает конечную точку Microsoft Graph REST API. Если не указано, по умолчанию используется "https://graph.microsoft.com". |
| virtual [MultipleServicesTokenProvider](../../aspose.email.clients.graph/graphclient/multipleservicestokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |
| virtual [Proxy](../../aspose.email.clients.graph/graphclient/proxy/) { get; set; } | Получает или задает данные для проксирования доступа к серверу Exchange. |
| virtual [Resource](../../aspose.email.clients.graph/graphclient/resource/) { get; set; } | Получает или задает тип ресурса. |
| virtual [ResourceId](../../aspose.email.clients.graph/graphclient/resourceid/) { get; set; } | Получает или задает идентификатор ресурса. Например, для пользователей это может быть имя пользователя (UPN) или идентификатор пользователя. |
| virtual [RetryPolicy](../../aspose.email.clients.graph/graphclient/retrypolicy/) { get; set; } | Получает или задает политику повторных попыток, используемую для ответов Microsoft Graph с кодами 429 и 503. |
| virtual [TenantId](../../aspose.email.clients.graph/graphclient/tenantid/) { get; set; } | Получает или задает идентификатор арендатора. |
| virtual [Timeout](../../aspose.email.clients.graph/graphclient/timeout/) { get; set; } | Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| virtual [TokenProvider](../../aspose.email.clients.graph/graphclient/tokenprovider/) { get; set; } | Получает или задает объект, позволяющий получать токен доступа OAuth. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.graph/graphclient/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| static [GetClient](../../aspose.email.clients.graph/graphclient/getclient/#getclient)(IMultipleServicesTokenProvider, string) | Инициализирует новый экземпляр класса, основанного на `GraphClient` |
| static [GetClient](../../aspose.email.clients.graph/graphclient/getclient/#getclient_1)(ITokenProvider, string) | Инициализирует новый экземпляр класса, основанного на `GraphClient` |
| static [GetClientAsync](../../aspose.email.clients.graph/graphclient/getclientasync/#getclientasync)(IMultipleServicesTokenProvider, string) | Инициализирует новый экземпляр класса, основанного на `GraphClient` |
| static [GetClientAsync](../../aspose.email.clients.graph/graphclient/getclientasync/#getclientasync_1)(ITokenProvider, string) | Инициализирует новый экземпляр класса, основанного на `GraphClient` |

### См. также

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


