---
title: "Класс ReminderAttendee"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.ReminderAttendee. Представляет получателя напоминания по электронной почте"
type: docs
weight: 820
url: /ru/net/aspose.email.calendar/reminderattendee/
---
## ReminderAttendee class

Представляет получателя email‑напоминания.

```csharp
public class ReminderAttendee
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReminderAttendee](reminderattendee/)(string) | Инициализирует новый экземпляр класса `ReminderAttendee`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email.calendar/reminderattendee/address/) { get; set; } | Получает или задает адрес электронной почты получателя. |

## Замечания

Используйте этот класс для указания получателей электронной почты для напоминаний типа Email. Каждый напоминатель может иметь несколько участников, указанных в коллекции [`Attendees`](../appointmentreminder/attendees/).

Указанный адрес электронной почты проверяется при создании объекта, чтобы убедиться, что это корректный SMTP‑адрес.

## Примеры

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Description = "Meeting starting soon";

// Добавить получателей
reminder.Attendees.Add(new ReminderAttendee("attendee1@domain.com"));
reminder.Attendees.Add(new ReminderAttendee("attendee2@domain.com"));

// Добавить к встрече
appointment.Reminders.Add(reminder);
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


