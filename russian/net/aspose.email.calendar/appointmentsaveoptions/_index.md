---
title: "Класс AppointmentSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.AppointmentSaveOptions класс. Базовый класс для параметров сохранения встреч; используйте AppointmentIcsSaveOptions или AppointmentMsgSaveOptions"
type: docs
weight: 540
url: /ru/net/aspose.email.calendar/appointmentsaveoptions/
---
## AppointmentSaveOptions class

Базовый класс для параметров сохранения встреч; используйте [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) или [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/).

```csharp
public abstract class AppointmentSaveOptions
```

## Свойства

| Имя | Описание |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | Получает формат, в который будет сохранена встреча. |

## Замечания

Этот абстрактный класс предоставляет базовую функциональность для сохранения встреч в различных форматах. Вы не должны создавать экземпляр этого класса напрямую; вместо этого используйте один из его производных классов:

* [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) for saving to iCalendar (ICS) format
* [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/) for saving to Outlook message (MSG) format

## Примеры

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Используйте AppointmentIcsSaveOptions для формата ICS
appointment.Save("appointment.ics", new AppointmentIcsSaveOptions());

// Используйте AppointmentMsgSaveOptions для формата MSG
appointment.Save("appointment.msg", new AppointmentMsgSaveOptions());
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


