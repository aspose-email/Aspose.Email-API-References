---
title: "Перечисление AppointmentSaveFormat"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.AppointmentSaveFormat. Указывает форматы, в которых можно сохранить встречу"
type: docs
weight: 530
url: /ru/net/aspose.email.calendar/appointmentsaveformat/
---
## AppointmentSaveFormat enumeration

Указывает форматы, в которых встреча может быть сохранена.

```csharp
public enum AppointmentSaveFormat
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Ics | `0` | Формат iCalendar (ICS). Стандартный формат календаря, совместимый с большинством календарных приложений. |
| Msg | `1` | Формат сообщения Outlook (MSG). Специфичный для Microsoft Outlook формат, сохраняющий дополнительные свойства MAPI. |

## Замечания

Эти значения определяют формат вывода при сохранении [`Appointment`](../appointment/) в файл или поток. Используйте вместе с методом [`Save`](../appointment/save/), указывая соответствующие параметры сохранения ([`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) для ICS или [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/) для MSG).

## Примеры

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Сохранить как файл ICS
appointment.Save("appointment.ics", new AppointmentIcsSaveOptions());

// Сохранить как файл MSG
appointment.Save("appointment.msg", new AppointmentMsgSaveOptions());
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


