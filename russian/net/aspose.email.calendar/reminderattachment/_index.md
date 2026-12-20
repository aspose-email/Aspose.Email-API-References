---
title: "Класс ReminderAttachment"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.ReminderAttachment. Представляет файл, прикреплённый к напоминанию, например звук аудио‑напоминания, предоставленный либо в виде встроенных данных, либо в виде URI."
type: docs
weight: 800
url: /ru/net/aspose.email.calendar/reminderattachment/
---
## ReminderAttachment class

Представляет файл, прикреплённый к напоминанию, например звук аудио‑напоминания, предоставляемый либо как встроенные данные, либо как URI.

```csharp
public class ReminderAttachment
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReminderAttachment](reminderattachment/#constructor)(byte[]) | Инициализирует новый экземпляр класса `ReminderAttachment` с встроенным содержимым. |
| [ReminderAttachment](reminderattachment/#constructor_1)(Uri) | Инициализирует новый экземпляр класса `ReminderAttachment`, который ссылается на своё содержимое через URI. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BinaryData](../../aspose.email.calendar/reminderattachment/binarydata/) { get; set; } | Получает или задаёт содержимое вложения, встроенное в календарь. Установка значения очищает [`Uri`](./uri/). |
| [Uri](../../aspose.email.calendar/reminderattachment/uri/) { get; set; } | Получает или задаёт расположение содержимого вложения. Установка значения очищает [`BinaryData`](./binarydata/). |

## Замечания

Используйте этот класс для прикрепления файлов к электронным письмам или аудио‑напоминаниям. Вы можете указать содержимое вложения двумя способами:

* [`BinaryData`](./binarydata/) - Embed the file content directly in the calendar
* [`Uri`](./uri/) - Reference an external file location

Только одно из этих свойств может быть установлено одновременно. Установка одного автоматически очищает другое.

## Примеры

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;

// Прикрепите звуковой файл для аудио‑напоминаний
reminder.Attachments.Add(new ReminderAttachment(new Uri("file://C:/sounds/alert.wav")));

// Или напрямую встроить двоичные данные
byte[] soundData = File.ReadAllBytes("alert.wav");
reminder.Attachments.Add(new ReminderAttachment(soundData));
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


