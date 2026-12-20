---
title: "CalendarWriter.Write"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод CalendarWriter. Записывает событие в календарь."
type: docs
weight: 30
url: /ru/net/aspose.email.calendar/calendarwriter/write/
---
## CalendarWriter.Write method

Записывает событие в календарь.

```csharp
public void Write(Appointment appointment)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| встреча | Встреча | Назначение для записи. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *appointment* равно `null`. |
| InvalidOperationException | Существующий календарь, в который добавляется событие, недействителен. |

## Замечания

Первый вызов записывает весь календарь; каждый последующий вызов добавляет к нему событие, поэтому через один writer можно записать любое количество событий.

Метод применяет параметры сохранения к *appointment*, что изменяет его `Action` и, когда параметры указывают их, его часовые пояса. Когда действие равно `AppointmentAction.Cancel`, событие записывается как отмена: его статус становится CANCELLED, к его сводке добавляется префикс "Canceled: ", а его напоминания удаляются.

### См. также

* class [Appointment](../../appointment/)
* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)


