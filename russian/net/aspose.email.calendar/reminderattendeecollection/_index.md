---
title: "Класс ReminderAttendeeCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.ReminderAttendeeCollection. Представляет список объектов ReminderAttendee, уведомляемых напоминанием."
type: docs
weight: 830
url: /ru/net/aspose.email.calendar/reminderattendeecollection/
---
## ReminderAttendeeCollection class

Представляет список объектов [`ReminderAttendee`](../reminderattendee/), уведомляемых напоминанием.

```csharp
public class ReminderAttendeeCollection : List<ReminderAttendee>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReminderAttendeeCollection](reminderattendeecollection/)() | Конструктор по умолчанию. |

## Замечания

Коллекция содержит получателей единственного [`AppointmentReminder`](../appointmentreminder/). Она используется в email‑напоминаниях, где каждый участник в списке получает сообщение‑напоминание.

Он наследуется от List, поэтому доступны все операции списка, такие как `Add`, `Remove`, `Count` и индексация.

## Примеры

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));
```

### См. также

* class [ReminderAttendee](../reminderattendee/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


