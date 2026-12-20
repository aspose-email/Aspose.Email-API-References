---
title: "Appointment.SetTimeZone"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Appointment. Устанавливает как часовой пояс начала, так и часовой пояс окончания события."
type: docs
weight: 390
url: /ru/net/aspose.email.calendar/appointment/settimezone/
---
## Appointment.SetTimeZone method

Устанавливает как часовой пояс начала, так и часовой пояс окончания события.

```csharp
public void SetTimeZone(string tzName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| tzName | String | Имя часового пояса IANA, например `America/New_York`, или идентификатор часового пояса Windows, например `Eastern Standard Time`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *tzName* равно `null`. |
| [AsposeException](../../../aspose.email/asposeexception/) | *tzName* не является распознанным часовым поясом. |

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


