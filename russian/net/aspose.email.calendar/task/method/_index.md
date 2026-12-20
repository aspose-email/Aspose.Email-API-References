---
title: "Task.Method"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Task. Получает или задает iTIP‑метод задачи, такой как запрос или публикация."
type: docs
weight: 90
url: /ru/net/aspose.email.calendar/task/method/
---
## Task.Method property

Получает или задает метод iTIP задачи, например запрос или публикацию.

```csharp
public TIPMethod Method { get; set; }
```

### Property Value

Значение [`TIPMethod`](../../tipmethod/); по умолчанию `TIPMethod.None`.

## Замечания

Метод сообщает получателю, что делать с задачей: `TIPMethod.Request` назначает её, `TIPMethod.Reply` отвечает на назначение, а `TIPMethod.Cancel` отменяет его. Когда значение равно `TIPMethod.None`, сохранение задачи записывает PUBLISH как METHOD iCalendar.

### См. также

* enum [TIPMethod](../../tipmethod/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


