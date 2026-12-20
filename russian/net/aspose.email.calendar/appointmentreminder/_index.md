---
title: "Класс AppointmentReminder"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.AppointmentReminder. Представляет напоминание о событии компонента iCalendar VALARM"
type: docs
weight: 510
url: /ru/net/aspose.email.calendar/appointmentreminder/
---
## AppointmentReminder class

Представляет напоминание о событии (компонент iCalendar VALARM).

```csharp
public class AppointmentReminder
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AppointmentReminder](appointmentreminder/)() | Инициализирует новый экземпляр класса `AppointmentReminder` с пустыми коллекциями участников и вложений. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Default15MinReminder](../../aspose.email.calendar/appointmentreminder/default15minreminder/) { get; } | Получает новое напоминание, которое показывает сообщение за 15 минут до начала события. |
| [Action](../../aspose.email.calendar/appointmentreminder/action/) { get; set; } | Получает или задает действие, происходящее при срабатывании напоминания, например отображение сообщения или отправка электронной почты. |
| [Attachments](../../aspose.email.calendar/appointmentreminder/attachments/) { get; } | Получает файлы, прикрепленные к напоминанию, например звук аудио‑напоминания. |
| [Attendees](../../aspose.email.calendar/appointmentreminder/attendees/) { get; } | Получает получателей электронного напоминания. |
| [Description](../../aspose.email.calendar/appointmentreminder/description/) { get; set; } | Получает или задает текст напоминания: сообщение для отображения или тело электронного напоминания. |
| [Duration](../../aspose.email.calendar/appointmentreminder/duration/) { get; set; } | Получает или задает интервал между повторениями напоминания. Используйте вместе с `Repeat`. |
| [Repeat](../../aspose.email.calendar/appointmentreminder/repeat/) { get; set; } | Получает или задает количество дополнительных повторов напоминания после первого срабатывания. Используйте вместе с `Duration`. |
| [Summary](../../aspose.email.calendar/appointmentreminder/summary/) { get; set; } | Получает или задает краткое описание напоминания, используемое в качестве темы электронного напоминания. |
| [Trigger](../../aspose.email.calendar/appointmentreminder/trigger/) { get; set; } | Получает или задает время срабатывания напоминания. |

## Замечания

Напоминание указывает календарному приложению выполнить действие в определенный момент до или после события, например отобразить сообщение, воспроизвести звук или отправить электронную почту. Добавляйте напоминания в [`Reminders`](../appointment/reminders/); событие может содержать несколько таких напоминаний.

Два свойства определяют напоминание: [`Action`](./action/), которое указывает, что происходит, и [`Trigger`](./trigger/), которое указывает, когда это происходит. Установите [`Duration`](./duration/) и [`Repeat`](./repeat/) вместе, чтобы напоминание срабатывало более одного раза.

Используйте [`Default15MinReminder`](./default15minreminder/) для типичного случая сообщения, отображаемого за четверть часа до начала события.

## Примеры

В этом примере добавляется напоминание, которое отправляет электронное письмо за час до начала события.

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Summary = "Monthly meeting";
reminder.Description = "The monthly meeting starts in one hour.";
reminder.Trigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(-1, 0, 0)),
    ReminderRelated.Start);
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));

appointment.Reminders.Add(reminder);
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


