---
title: "Перечисление AppointmentFlags"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.AppointmentFlags. Флаги, описывающие специальные характеристики встречи"
type: docs
weight: 450
url: /ru/net/aspose.email.calendar/appointmentflags/
---
## AppointmentFlags enumeration

Флаги, описывающие специальные характеристики встречи.

```csharp
[Flags]
public enum AppointmentFlags
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Указывает, что никаких конкретных флагов не установлено. Встреча не имеет специальных характеристик. |
| AllDayEvent | `1` | Встреча является событием на весь день. Оно охватывает весь день и отображается как элемент на весь день в календарях. |

## Замечания

Это перечисление поддерживает побитовые комбинации значений флагов для указания нескольких характеристик встречи. Используйте свойство [`Flags`](../appointment/flags/), чтобы установить или проверить флаги встречи.

В настоящее время определён только флаг AllDayEvent, но в будущем могут быть добавлены дополнительные флаги.

## Примеры

[C#]

```csharp
var appointment = new Appointment("Team Meeting", new DateTime(2026, 10, 31, 9, 0, 0), 
    new DateTime(2026, 10, 31, 17, 0, 0), organizer, attendees);

// Отметить как событие на весь день
appointment.Flags = AppointmentFlags.AllDayEvent;

// Проверить, является ли оно событием на весь день
if ((appointment.Flags & AppointmentFlags.AllDayEvent) == AppointmentFlags.AllDayEvent)
{
    Console.WriteLine("This is an all-day event");
}
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


