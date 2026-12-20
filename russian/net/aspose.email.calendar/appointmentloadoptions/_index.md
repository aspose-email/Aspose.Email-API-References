---
title: "Класс AppointmentLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.AppointmentLoadOptions. Представляет параметры для загрузки встречи из файла iCalendar формата ICS"
type: docs
weight: 480
url: /ru/net/aspose.email.calendar/appointmentloadoptions/
---
## AppointmentLoadOptions class

Представляет параметры загрузки встречи из файла ICS (iCalendar).

```csharp
public class AppointmentLoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AppointmentLoadOptions](appointmentloadoptions/)() | Инициализирует новый экземпляр класса `AppointmentLoadOptions` с настройками по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ApplyLocalTZ](../../aspose.email.calendar/appointmentloadoptions/applylocaltz/) { get; set; } | Получает или задает, следует ли преобразовывать время начала и окончания события в локальный часовой пояс компьютера. По умолчанию `false`. |
| [DetectEncoding](../../aspose.email.calendar/appointmentloadoptions/detectencoding/) { get; set; } | Получает или задает, следует ли определять кодировку текста данных по их маркеру порядка байтов (BOM). По умолчанию `false`. |
| [EventIndex](../../aspose.email.calendar/appointmentloadoptions/eventindex/) { get; set; } | Получает или задает нулевой индекс события (VEVENT), которое следует загрузить, когда календарь содержит несколько. Для [`CalendarReader`](../calendarreader/) это индекс первого события для чтения. По умолчанию 0. |
| [IgnoreSmtpAddressCheck](../../aspose.email.calendar/appointmentloadoptions/ignoresmtpaddresscheck/) { get; set; } | Получает или задает, следует ли пропускать проверку адресов электронной почты участников. Когда `false`, адрес участника, не являющийся действительным SMTP‑адресом, вызывает исключение. По умолчанию `true`. |

## Замечания

Класс `AppointmentLoadOptions` предоставляет настраиваемые параметры для изменения способа загрузки встреч из файла iCalendar. Эти параметры включают определение кодировки файла, применение локального часового пояса и игнорирование проверки SMTP‑адресов во время процесса загрузки.

## Примеры

В этом примере показано, как настроить и использовать `AppointmentLoadOptions` для загрузки встречи с пользовательскими настройками.

[C#]

```csharp
// Создайте экземпляр AppointmentLoadOptions с пользовательскими настройками
var loadOptions = new AppointmentLoadOptions
{
    DetectEncoding = true,
    ApplyLocalTZ = true,
    IgnoreSmtpAddressCheck = true
};

// Загрузите встречу из файла ICS, используя указанные параметры загрузки
var appointment = Appointment.Load("appRequest.ics", loadOptions);
```

[Visual Basic]

```csharp
' Create an instance of AppointmentLoadOptions with custom settings
Dim loadOptions As New AppointmentLoadOptions With {
    .DetectEncoding = True,
    .ApplyLocalTZ = True,
    .IgnoreSmtpAddressCheck = True
}

' Load the appointment from the ICS file using the specified load options
Dim appointment As Appointment = Appointment.Load("appRequest.ics", loadOptions)
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


