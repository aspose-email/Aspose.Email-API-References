---
title: "AppointmentLoadOptions.IgnoreSmtpAddressCheck"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство AppointmentLoadOptions. Получает или задаёт, следует ли пропускать проверку адресов электронной почты участников. Когда значение false, адрес участника, не являющийся корректным SMTP‑адресом, вызывает исключение. По умолчанию — true."
type: docs
weight: 50
url: /ru/net/aspose.email.calendar/appointmentloadoptions/ignoresmtpaddresscheck/
---
## AppointmentLoadOptions.IgnoreSmtpAddressCheck property

Получает или задает, следует ли пропускать проверку адресов электронной почты участников. Когда `false`, адрес участника, не являющийся действительным SMTP‑адресом, вызывает исключение. По умолчанию `true`.

```csharp
public bool IgnoreSmtpAddressCheck { get; set; }
```

### Property Value

`true` — принимать любой адрес участника в том виде, в каком он хранится в файле; `false` — отклонять адреса, не являющиеся корректными SMTP‑адресами.

## Замечания

Сохраняйте значение по умолчанию при загрузке файлов, созданных другими приложениями, поскольку они могут использовать адреса, не являющиеся SMTP, например отличительное имя Exchange или URI MAILTO с параметрами.

### См. также

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


