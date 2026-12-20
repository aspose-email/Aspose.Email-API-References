---
title: "Класс GraphThrottlingException"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Graph.GraphThrottlingException. Представляет ограничение скорости или временный ответ службы Microsoft Graph."
type: docs
weight: 14670
url: /ru/net/aspose.email.clients.graph/graphthrottlingexception/
---
## GraphThrottlingException class

Представляет throttling или временный ответ сервиса Microsoft Graph.

```csharp
public class GraphThrottlingException : Exception
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GraphThrottlingException](graphthrottlingexception/)(HttpStatusCode, string, TimeSpan?, int, WebHeaderCollection, string) | Инициализирует новый экземпляр класса `GraphThrottlingException`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ClientRequestId](../../aspose.email.clients.graph/graphthrottlingexception/clientrequestid/) { get; } | Возвращает идентификатор клиентского запроса, если он присутствует. |
| [Headers](../../aspose.email.clients.graph/graphthrottlingexception/headers/) { get; } | Возвращает заголовки ответа, полученные из ответа с ограничением скорости. |
| [RequestId](../../aspose.email.clients.graph/graphthrottlingexception/requestid/) { get; } | Возвращает идентификатор запроса Microsoft Graph, если он присутствует. |
| [RetryAfter](../../aspose.email.clients.graph/graphthrottlingexception/retryafter/) { get; } | Возвращает значение Retry-After, возвращённое Microsoft Graph, если оно присутствует. |
| [RetryAfterHeader](../../aspose.email.clients.graph/graphthrottlingexception/retryafterheader/) { get; } | Возвращает необработанное значение заголовка Retry-After, возвращённое Microsoft Graph, если оно присутствует. |
| [RetryAttempts](../../aspose.email.clients.graph/graphthrottlingexception/retryattempts/) { get; } | Возвращает количество попыток повторного запроса, выполненных до возникновения исключения. |
| [StatusCode](../../aspose.email.clients.graph/graphthrottlingexception/statuscode/) { get; } | Возвращает код статуса HTTP, возвращённый Microsoft Graph. |
| [StatusDescription](../../aspose.email.clients.graph/graphthrottlingexception/statusdescription/) { get; } | Возвращает описание статуса HTTP, возвращённое Microsoft Graph. |

### См. также

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


