---
title: "AppointmentIcsSaveOptions.CreateNew"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentIcsSaveOptions. Получает или задаёт, создавать ли новый календарь true (по умолчанию) или добавлять событие в конец существующего false"
type: docs
weight: 40
url: /ru/net/aspose.email.calendar/appointmenticssaveoptions/createnew/
---
## AppointmentIcsSaveOptions.CreateNew property

Получает или задает, создавать ли новый календарь (`true`, значение по умолчанию) или добавлять событие в конец существующего (`false`).

```csharp
public bool CreateNew { get; set; }
```

### Property Value

`true` — записать полный календарь, заменяющий содержимое цели; `false` — добавить событие в уже существующий календарь.

## Примеры

В этом примере записываются два события в один файл ICS.

[C#]

```csharp
first.Save("calendar.ics", new AppointmentIcsSaveOptions { CreateNew = true });
second.Save("calendar.ics", new AppointmentIcsSaveOptions { CreateNew = false });
```

### См. также

* class [AppointmentIcsSaveOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmenticssaveoptions/)
* assembly [Aspose.Email](../../../)


