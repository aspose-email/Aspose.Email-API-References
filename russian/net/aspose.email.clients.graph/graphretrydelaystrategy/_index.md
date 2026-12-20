---
title: "Перечисление GraphRetryDelayStrategy"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Graph.GraphRetryDelayStrategy enum. Указывает, как рассчитываются задержки повторных попыток для временных ответов Microsoft Graph"
type: docs
weight: 14650
url: /ru/net/aspose.email.clients.graph/graphretrydelaystrategy/
---
## GraphRetryDelayStrategy enumeration

Указывает, как рассчитываются задержки повторных попыток для временных ответов Microsoft Graph.

```csharp
public enum GraphRetryDelayStrategy
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| RetryAfterThenExponentialBackoffWithJitter | `0` | Использует Retry-After, когда он предоставлен Microsoft Graph, иначе переходит к экспоненциальному откату с джиттером. |
| RetryAfterOnly | `1` | Использует только Retry-After. Если ответ не содержит Retry-After, запрос не повторяется. |
| ExponentialBackoffWithJitter | `2` | Всегда использует экспоненциальный откат с джиттером. |

### См. также

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


