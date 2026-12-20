---
title: "Перечисление AppointmentClass"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.AppointmentClass. Определяет классификацию доступа к событию свойства iCalendar CLASS"
type: docs
weight: 430
url: /ru/net/aspose.email.calendar/appointmentclass/
---
## AppointmentClass enumeration

Определяет классификацию доступа к событию (свойство iCalendar CLASS).

```csharp
public enum AppointmentClass
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| NotDefined | `-1` | Классификация не установлена. Приложение календаря может использовать поведение по умолчанию. |
| Public | `0` | Публичный доступ. Событие публично видно всем пользователям с доступом к календарю. |
| Private | `1` | Приватный доступ. Событие является приватным и может быть ограничено конкретными пользователями. |
| Confidential | `2` | Конфиденциальный доступ. Событие конфиденциально, и доступ к нему может быть сильно ограничен. |

## Замечания

Эти значения указывают, кто может просматривать или получать доступ к событию в календаре. Используйте свойство [`Class`](../appointment/class/), чтобы установить классификацию ваших встреч.

Свойство CLASS является частью стандарта iCalendar (RFC 5545) и используется приложениями календаря для определения контроля доступа к событиям.

## Примеры

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Class = AppointmentClass.Private;
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


