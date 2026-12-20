---
title: "Класс GraphRetryPolicy"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Graph.GraphRetryPolicy. Настраивает автоматическую обработку повторных попыток для временных ответов Microsoft Graph"
type: docs
weight: 14660
url: /ru/net/aspose.email.clients.graph/graphretrypolicy/
---
## GraphRetryPolicy class

Настраивает автоматическую обработку повторных попыток для временных ответов Microsoft Graph.

```csharp
public class GraphRetryPolicy
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GraphRetryPolicy](graphretrypolicy/)() | Инициализирует новый экземпляр класса `GraphRetryPolicy`. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Default](../../aspose.email.clients.graph/graphretrypolicy/default/) { get; } | Получает политику повторных попыток Microsoft Graph по умолчанию. |
| [BaseDelay](../../aspose.email.clients.graph/graphretrypolicy/basedelay/) { get; set; } | Получает или задаёт базовую задержку, используемую для экспоненциального отката, когда заголовок Retry-After недоступен. |
| [DelayStrategy](../../aspose.email.clients.graph/graphretrypolicy/delaystrategy/) { get; set; } | Получает или задаёт стратегию задержки. |
| [Enabled](../../aspose.email.clients.graph/graphretrypolicy/enabled/) { get; set; } | Получает или задаёт значение, указывающее, включены ли автоматические повторные попытки. |
| [MaxDelay](../../aspose.email.clients.graph/graphretrypolicy/maxdelay/) { get; set; } | Получает или задаёт максимальную задержку, используемую для экспоненциального отката, когда заголовок Retry-After недоступен. |
| [MaxRetryAttempts](../../aspose.email.clients.graph/graphretrypolicy/maxretryattempts/) { get; set; } | Получает или задаёт максимальное количество попыток повторного запроса после первоначального запроса. |

### См. также

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


