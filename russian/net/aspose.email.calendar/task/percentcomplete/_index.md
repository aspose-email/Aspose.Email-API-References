---
title: "Task.PercentComplete"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Task. Получает или задает, насколько задача выполнена в процентах"
type: docs
weight: 110
url: /ru/net/aspose.email.calendar/task/percentcomplete/
---
## Task.PercentComplete property

Получает или задает степень выполнения задачи в процентах.

```csharp
public float PercentComplete { get; set; }
```

### Property Value

Значение от 0 до 100, где 0 означает, что работа не выполнена, а 100 — что задача завершена.

## Замечания

Это значение независимо от [`Status`](../status/), поэтому устанавливайте оба при изменении прогресса, например 100 вместе с `TaskStatus.Complete`.

### См. также

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


