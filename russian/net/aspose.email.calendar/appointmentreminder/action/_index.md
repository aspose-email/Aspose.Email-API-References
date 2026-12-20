---
title: "AppointmentReminder.Action"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentReminder. Получает или задает, что происходит при срабатывании напоминания, например отображение сообщения или отправка электронного письма."
type: docs
weight: 30
url: /ru/net/aspose.email.calendar/appointmentreminder/action/
---
## AppointmentReminder.Action property

Получает или задает действие, происходящее при срабатывании напоминания, например отображение сообщения или отправка электронной почты.

```csharp
public ReminderAction Action { get; set; }
```

### Property Value

Значение [`ReminderAction`](../../reminderaction/); по умолчанию None.

## Замечания

Действие определяет, какие из остальных свойств используются: для Display требуется [`Description`](../description/), для Email — [`Summary`](../summary/), [`Description`](../description/) и [`Attendees`](../attendees/), а для Audio может использоваться звуковой файл из [`Attachments`](../attachments/).

### См. также

* enum [ReminderAction](../../reminderaction/)
* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


