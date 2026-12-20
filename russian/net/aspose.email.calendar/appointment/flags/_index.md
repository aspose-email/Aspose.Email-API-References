---
title: "Appointment.Flags"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает или задаёт флаги события, например длится ли оно весь день."
type: docs
weight: 110
url: /ru/net/aspose.email.calendar/appointment/flags/
---
## Appointment.Flags property

Получает или задаёт флаги события, например, длится ли оно весь день.

```csharp
public AppointmentFlags Flags { get; set; }
```

### Property Value

Комбинация значений [`AppointmentFlags`](../../appointmentflags/); значение по умолчанию — `AppointmentFlags.None`.

## Примеры

В этом примере событие помечается как целодневное.

[C#]

```csharp
appointment.Flags = AppointmentFlags.AllDayEvent;
```

### См. также

* enum [AppointmentFlags](../../appointmentflags/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


