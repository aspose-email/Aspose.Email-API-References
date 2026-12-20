---
title: "Appointment.GetAppointmentText"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Appointment. Возвращает детали встречи, отформатированные с использованием указанных шаблонов"
type: docs
weight: 350
url: /ru/net/aspose.email.calendar/appointment/getappointmenttext/
---
## GetAppointmentText(AppointmentFormattingOptions) {#getappointmenttext_1}

Возвращает детали встречи, отформатированные с использованием указанных шаблонов.

```csharp
public string GetAppointmentText(AppointmentFormattingOptions formattingOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| formattingOptions | AppointmentFormattingOptions | Шаблоны для форматирования деталей. Используйте [`CreateAsHtml`](../../appointmentformattingoptions/createashtml/), чтобы получить HTML. |

### Возвращаемое значение

Заголовок, организатор, время начала и окончания, часовой пояс, место и описание встречи.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *formattingOptions* равно `null`. |

### См. также

* class [AppointmentFormattingOptions](../../appointmentformattingoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## GetAppointmentText() {#getappointmenttext}

Возвращает детали встречи в виде простого текста.

```csharp
public string GetAppointmentText()
```

### Возвращаемое значение

Заголовок, организатор, время начала и окончания, часовой пояс, местоположение и описание встречи, отформатированные с помощью шаблонов обычного текста по умолчанию.

### См. также

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


