---
title: "AppointmentLoadOptions.DetectEncoding"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentLoadOptions. Получает или задаёт, следует ли определять кодировку текста данных по маркеру порядка байтов (BOM). По умолчанию — false."
type: docs
weight: 30
url: /ru/net/aspose.email.calendar/appointmentloadoptions/detectencoding/
---
## AppointmentLoadOptions.DetectEncoding property

Получает или задает, следует ли определять кодировку текста данных по их маркеру порядка байтов (BOM). По умолчанию `false`.

```csharp
public bool DetectEncoding { get; set; }
```

### Property Value

`true` — использовать кодировку из маркера порядка байтов; `false` — читать данные как UTF-8.

## Замечания

Включите эту опцию для файлов, сохранённых в кодировке Unicode, отличной от UTF-8, например UTF-16, чтобы символы вне ASCII в теме, описании или месте проведения читались корректно.

### См. также

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


