---
title: "AppointmentReminder.Repeat"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentReminder. Получает или задает, сколько раз повторяется напоминание после первого срабатывания. Используйте вместе с Duration."
type: docs
weight: 80
url: /ru/net/aspose.email.calendar/appointmentreminder/repeat/
---
## AppointmentReminder.Repeat property

Получает или задает количество дополнительных повторов напоминания после первого срабатывания. Используйте вместе с `Duration`.

```csharp
public int Repeat { get; set; }
```

### Property Value

Количество дополнительных срабатываний напоминания; по умолчанию 0.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Назначенное значение отрицательное. |

## Примеры

В этом примере напоминание повторяется ещё три раза с интервалом в пять минут.

[C#]

```csharp
reminder.Repeat = 3;
reminder.Duration = new ReminderDuration(new TimeSpan(0, 5, 0));
```

### См. также

* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


