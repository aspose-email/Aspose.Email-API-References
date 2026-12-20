---
title: "Appointment.SequenceId"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает номер последовательности ревизии события из свойства iCalendar SEQUENCE, считанный из источника."
type: docs
weight: 250
url: /ru/net/aspose.email.calendar/appointment/sequenceid/
---
## Appointment.SequenceId property

Получает номер последовательности ревизии события (свойство iCalendar SEQUENCE), как прочитано из источника.

```csharp
public string SequenceId { get; }
```

### Property Value

Номер ревизии события в виде строки или `null`, если в источнике его не было.

### Исключения

| исключение | условие |
| --- | --- |
| FormatException | Считанное из источника значение не является числом. |

## Замечания

Свойство доступно только для чтения вызывающими; число, записываемое в файл или сообщение, выбирается параметрами сохранения или перегрузкой [`RequestApointment`](../requestapointment/), принимающей номер последовательности.

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


