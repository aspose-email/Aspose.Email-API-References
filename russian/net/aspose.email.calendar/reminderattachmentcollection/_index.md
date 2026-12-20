---
title: "Класс ReminderAttachmentCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.ReminderAttachmentCollection. Представляет список объектов ReminderAttachment, прикреплённых к напоминанию"
type: docs
weight: 810
url: /ru/net/aspose.email.calendar/reminderattachmentcollection/
---
## ReminderAttachmentCollection class

Представляет список объектов [`ReminderAttachment`](../reminderattachment/), прикреплённых к напоминанию.

```csharp
public class ReminderAttachmentCollection : List<ReminderAttachment>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReminderAttachmentCollection](reminderattachmentcollection/)() | Конструктор по умолчанию. |

## Замечания

Коллекция содержит вложения единственного [`AppointmentReminder`](../appointmentreminder/), например звуковой файл, воспроизводимый аудио‑напоминанием, или файлы, отправляемые с электронным напоминанием.

Он наследуется от List, поэтому доступны все операции списка, такие как `Add`, `Remove`, `Count` и индексация.

## Примеры

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Audio;
reminder.Attachments.Add(new ReminderAttachment(new Uri("file:///sounds/alarm.wav")));
```

### См. также

* class [ReminderAttachment](../reminderattachment/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


