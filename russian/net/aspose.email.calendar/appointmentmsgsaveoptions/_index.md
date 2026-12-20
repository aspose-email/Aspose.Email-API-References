---
title: "Класс AppointmentMsgSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.AppointmentMsgSaveOptions. Представляет параметры для сохранения встречи или назначения в виде файла сообщения Outlook MSG."
type: docs
weight: 500
url: /ru/net/aspose.email.calendar/appointmentmsgsaveoptions/
---
## AppointmentMsgSaveOptions class

Представляет параметры сохранения встречи или совещания в виде файла сообщения Outlook (MSG).

```csharp
public sealed class AppointmentMsgSaveOptions : AppointmentSaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AppointmentMsgSaveOptions](appointmentmsgsaveoptions/)() | Инициализирует новый экземпляр класса `AppointmentMsgSaveOptions` с настройками по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | Получает формат, в который будет сохранена встреча. |

## Замечания

Этот класс полезен для преобразования событий iCalendar в совместимые с Outlook форматы сообщений, при этом сохраняет важные детали события, такие как организатор, участники и их статус ответа, шаблон повторения и напоминания.

Он не имеет собственных настроек, кроме унаследованного [`SaveFormat`](../appointmentsaveoptions/saveformat/), который всегда равен Msg. Чтобы сохранять в формате iCalendar и контролировать, как записывается файл, используйте [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/).

## Примеры

Этот пример демонстрирует, как загрузить событие из файла ICS и сохранить его как файл .msg, используя `AppointmentMsgSaveOptions`.

[C#]

```csharp
// Загрузите событие календаря из файла ICS
var calendarEvent = Appointment.Load("event.ics");

// Сохраните событие как файл .msg, используя AppointmentMsgSaveOptions
calendarEvent.Save("event.msg", new AppointmentMsgSaveOptions());
```

[Visual Basic]

```csharp
' Load the calendar event from an ICS file
Dim calendarEvent As Appointment = Appointment.Load("event.ics")

' Save the event as a .msg file using AppointmentMsgSaveOptions
calendarEvent.Save("event.msg", New AppointmentMsgSaveOptions())
```

### См. также

* class [AppointmentSaveOptions](../appointmentsaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


