---
title: "Appointment.Reminders"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает напоминания (сигналы) события"
type: docs
weight: 240
url: /ru/net/aspose.email.calendar/appointment/reminders/
---
## Appointment.Reminders property

Получает напоминания (будильники) события.

```csharp
public AppointmentReminderCollection Reminders { get; }
```

### Property Value

Коллекция [`AppointmentReminderCollection`](../../appointmentremindercollection/) с сигналами события, которая пуста для новой встречи.

## Замечания

Коллекция доступна только для чтения как свойство, но её содержимое можно изменять. Событие может содержать несколько напоминаний, каждое со своим действием и триггером.

## Примеры

[C#]

```csharp
appointment.Reminders.Add(AppointmentReminder.Default15MinReminder);
```

### См. также

* class [AppointmentReminderCollection](../../appointmentremindercollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


