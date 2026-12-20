---
title: "Перечисление AppointmentStatus"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.AppointmentStatus. Определяет общий статус подтверждения события свойства iCalendar STATUS"
type: docs
weight: 550
url: /ru/net/aspose.email.calendar/appointmentstatus/
---
## AppointmentStatus enumeration

Определяет общий статус подтверждения события (свойство iCalendar STATUS).

```csharp
public enum AppointmentStatus
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| NotDefined | `-1` | Статус не установлен. Свойство STATUS не записывается в файл iCalendar. |
| Cancelled | `0` | Событие отменено. Оно сохраняется в календаре, чтобы участники были уведомлены, что оно не состоится. |
| Tentative | `1` | Событие предварительное. Организатор еще не подтвердил его, поэтому оно может быть изменено или отменено. |
| Confirmed | `2` | Событие подтверждено. Организатор обязался его провести, и ожидается, что оно состоится согласно расписанию. |

## Замечания

Статус описывает, подтверждено ли событие организатором, является ли оно предварительным или отменено. Он хранится в свойстве STATUS компонента VEVENT, как определено в RFC 5545.

В отличие от [`MSBusyStatus`](../msbusystatus/), который управляет отображением времени в календаре, это значение описывает состояние самого события.

## Примеры

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Status = AppointmentStatus.Confirmed;
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


