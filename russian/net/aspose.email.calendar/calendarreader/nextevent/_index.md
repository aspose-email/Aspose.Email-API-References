---
title: "CalendarReader.NextEvent"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод CalendarReader. Считывает следующее событие и делает его доступным в Current."
type: docs
weight: 80
url: /ru/net/aspose.email.calendar/calendarreader/nextevent/
---
## CalendarReader.NextEvent method

Читает следующее событие и делает его доступным в `Current`.

```csharp
public bool NextEvent()
```

### Возвращаемое значение

`true`, если событие было считано и его можно получить из [`Current`](../current/); `false`, если больше нет событий.

## Замечания

Первый вызов считывает событие по индексу [`EventIndex`](../../appointmentloadoptions/eventindex/), что позволяет пропустить события в начале календаря.

### См. также

* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


