---
title: "Appointment.EndTimeZone"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает или задает часовой пояс окончания события."
type: docs
weight: 100
url: /ru/net/aspose.email.calendar/appointment/endtimezone/
---
## Appointment.EndTimeZone property

Получает или задаёт часовой пояс окончания события.

```csharp
public string EndTimeZone { get; set; }
```

### Property Value

Идентификатор часового пояса, в котором выражена [`EndDate`](../enddate/), или `null`, если событие не содержит часового пояса.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *value* равно `null`. |
| [AsposeException](../../../aspose.email/asposeexception/) | *value* не является распознанным часовым поясом. |

## Замечания

Принимает название часового пояса IANA, например `America/New_York`, или идентификатор часового пояса Windows, например `Eastern Standard Time`. В любой из форм идентификатор нормализуется, поэтому считанное значение может отличаться от установленного.

Используйте [`SetTimeZone`](../settimezone/) для одновременной установки часовых поясов начала и окончания, или [`ResetTimeZone`](../resettimezone/) для установки обоих в часовой пояс компьютера.

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


