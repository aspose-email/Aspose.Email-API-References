---
title: "Перечисление AppointmentTransparency"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.AppointmentTransparency. Определяет, блокирует ли событие время в поисках свободного/занятого, свойство iCalendar TRANSP property"
type: docs
weight: 560
url: /ru/net/aspose.email.calendar/appointmenttransparency/
---
## AppointmentTransparency enumeration

Определяет, блокирует ли событие время в поиске свободного/занятого (свойство iCalendar TRANSP).

```csharp
public enum AppointmentTransparency
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| NotDefined | `-1` | Прозрачность не установлена. Приложение календаря будет использовать поведение по умолчанию. |
| Transparent | `0` | Событие не блокирует время и отображается как свободное. Период доступен для планирования. |
| Opaque | `2` | Событие блокирует время и отображается как занятое. Период недоступен для планирования. |

## Замечания

Эти значения определяют, как событие отображается в поисках свободного/занятого и расчётах доступности календаря. Используйте свойство [`Transparency`](../appointment/transparency/), чтобы задать прозрачность ваших встреч.

Свойство TRANSP является частью стандарта iCalendar (RFC 5545) и влияет на то, как приложения календарей других пользователей отображают вашу доступность.

## Примеры

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Transparency = AppointmentTransparency.Opaque;
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


