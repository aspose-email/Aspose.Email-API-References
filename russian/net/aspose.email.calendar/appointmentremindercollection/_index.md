---
title: "Класс AppointmentReminderCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.AppointmentReminderCollection. Коллекция объектов AppointmentReminder, представляющих напоминания для встречи."
type: docs
weight: 520
url: /ru/net/aspose.email.calendar/appointmentremindercollection/
---
## AppointmentReminderCollection class

Коллекция объектов [`AppointmentReminder`](../appointmentreminder/), представляющих напоминания для встречи.

```csharp
public class AppointmentReminderCollection : List<AppointmentReminder>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AppointmentReminderCollection](appointmentremindercollection/)() | Конструктор по умолчанию. |

## Замечания

Этот класс коллекции предоставляет строго типизированный список напоминаний, который можно использовать для управления несколькими объектами напоминаний для встречи. Он поддерживает стандартные операции над коллекциями, такие как добавление, удаление и перебор напоминаний.

Используйте свойство [`Reminders`](../appointment/reminders/), чтобы получить доступ к коллекции напоминаний встречи.

## Примеры

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Добавьте напоминание к встрече
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Display;
reminder.Description = "Meeting starting in 15 minutes";
appointment.Reminders.Add(reminder);

// Переберите напоминания
foreach (var rem in appointment.Reminders)
{
    Console.WriteLine(rem.Description);
}
```

### См. также

* class [AppointmentReminder](../appointmentreminder/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


