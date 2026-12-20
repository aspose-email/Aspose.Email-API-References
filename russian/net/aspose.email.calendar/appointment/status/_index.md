---
title: "Appointment.Status"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает или задаёт статус события, например tentative или confirmed, свойство iCalendar STATUS. Значение по умолчанию для новой записи — AppointmentStatus.Tentative."
type: docs
weight: 280
url: /ru/net/aspose.email.calendar/appointment/status/
---
## Appointment.Status property

Получает или задает статус события, например предварительный или подтверждённый (свойство iCalendar STATUS). Значение по умолчанию для новой встречи — `AppointmentStatus.Tentative`.

```csharp
public AppointmentStatus Status { get; set; }
```

### Property Value

Значение [`AppointmentStatus`](../../appointmentstatus/), описывающее состояние самого события.

## Замечания

[`CancelAppointment`](../cancelappointment/) sets the status to `AppointmentStatus.Cancelled` in the cancellation it produces, so there is no need to set it by hand when calling off a meeting.

### См. также

* enum [AppointmentStatus](../../appointmentstatus/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


