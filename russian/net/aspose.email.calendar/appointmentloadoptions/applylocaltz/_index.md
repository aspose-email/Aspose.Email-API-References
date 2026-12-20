---
title: "AppointmentLoadOptions.ApplyLocalTZ"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentLoadOptions. Получает или задает, следует ли преобразовывать время начала и окончания события в локальный часовой пояс компьютера. Значение по умолчанию — false."
type: docs
weight: 20
url: /ru/net/aspose.email.calendar/appointmentloadoptions/applylocaltz/
---
## AppointmentLoadOptions.ApplyLocalTZ property

Получает или задает, следует ли преобразовывать время начала и окончания события в локальный часовой пояс компьютера. По умолчанию `false`.

```csharp
public bool ApplyLocalTZ { get; set; }
```

### Property Value

`true` — преобразовать время в локальный часовой пояс; `false` — оставить его таким, как хранится в файле.

## Замечания

Когда эта опция имеет значение `false`, время возвращается так, как записано в файле, что для большинства календарей означает UTC. Включите её, чтобы отображать событие в часовом поясе текущего компьютера.

### См. также

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


