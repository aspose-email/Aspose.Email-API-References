---
title: "Перечисление ReminderAction"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.ReminderAction. Определяет, что происходит, когда напоминание вызывает свойство iCalendar ACTION property"
type: docs
weight: 790
url: /ru/net/aspose.email.calendar/reminderaction/
---
## ReminderAction enumeration

Определяет, что происходит, когда срабатывает напоминание (свойство iCalendar ACTION).

```csharp
public enum ReminderAction
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Audio | `0` | Воспроизводит звук. Используйте вместе с [`Attachments`](../appointmentreminder/attachments/), чтобы указать звуковой файл. |
| Display | `1` | Отображает диалоговое окно сообщения. Текст сообщения указывается в [`Description`](../appointmentreminder/description/). |
| Email | `2` | Отправляет уведомление по электронной почте. Используйте [`Attendees`](../appointmentreminder/attendees/), чтобы указать получателей, и [`Description`](../appointmentreminder/description/) для текста сообщения. |
| Procedure | `3` | Запускает процедуру или скрипт. Не часто поддерживается всеми календарными приложениями. |
| None | `4` | Ничего не делает. Уведомление не происходит, когда срабатывает напоминание. |

## Замечания

Эти значения определяют тип уведомления, которое происходит, когда срабатывает напоминание. Каждый тип действия поддерживает разные свойства — например, действия Email поддерживают [`Attendees`](../appointmentreminder/attendees/) и [`Attachments`](../appointmentreminder/attachments/), в то время как действия Audio поддерживают [`Attachments`](../appointmentreminder/attachments/) для звукового файла.

Используйте свойство [`Action`](../appointmentreminder/action/), чтобы задать, как вы хотите получать уведомления от напоминаний.

## Примеры

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Description = "Meeting starting soon";
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


