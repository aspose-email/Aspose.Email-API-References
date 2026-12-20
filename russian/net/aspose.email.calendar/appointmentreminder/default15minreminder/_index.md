---
title: "AppointmentReminder.Default15MinReminder"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentReminder. Возвращает новое напоминание, которое показывает сообщение за 15 минут до начала события."
type: docs
weight: 20
url: /ru/net/aspose.email.calendar/appointmentreminder/default15minreminder/
---
## AppointmentReminder.Default15MinReminder property

Получает новое напоминание, которое показывает сообщение за 15 минут до начала события.

```csharp
public static AppointmentReminder Default15MinReminder { get; }
```

### Property Value

Объект [`AppointmentReminder`](../), у которого [`Action`](../action/) установлен в Display, а [`Trigger`](../trigger/) — за 15 минут до начала события.

## Замечания

Каждый вызов возвращает новый экземпляр, поэтому полученное здесь напоминание можно изменить, не затрагивая другие события.

## Примеры

[C#]

```csharp
appointment.Reminders.Add(AppointmentReminder.Default15MinReminder);
```

### См. также

* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


