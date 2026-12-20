---
title: "Appointment.Transparency"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает или задает, блокирует ли событие время в поисках свободного/занятого (free/busy) через свойство iCalendar TRANSP. Значение по умолчанию для новой встречи — AppointmentTransparency.Opaque."
type: docs
weight: 300
url: /ru/net/aspose.email.calendar/appointment/transparency/
---
## Appointment.Transparency property

Получает или задает, блокирует ли событие время в поиске свободного/занятого (свойство iCalendar TRANSP). Значение по умолчанию для новой встречи — `AppointmentTransparency.Opaque`.

```csharp
public AppointmentTransparency Transparency { get; set; }
```

### Property Value

`AppointmentTransparency.Opaque` чтобы занять время, или `AppointmentTransparency.Transparent` чтобы оставить его доступным.

## Замечания

Это стандартный способ iCalendar отображать доступность. Microsoft Outlook и Exchange используют [`MicrosoftBusyStatus`](../microsoftbusystatus/) вместо него, который различает дополнительные состояния, такие как tentative и out of office.

### См. также

* enum [AppointmentTransparency](../../appointmenttransparency/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


