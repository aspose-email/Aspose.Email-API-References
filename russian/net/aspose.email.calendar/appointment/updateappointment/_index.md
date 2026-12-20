---
title: "Appointment.UpdateAppointment"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Appointment. Создает обновление этой встречи для отправки её участникам"
type: docs
weight: 420
url: /ru/net/aspose.email.calendar/appointment/updateappointment/
---
## UpdateAppointment() {#updateappointment}

Создает обновление этой встречи для отправки её участникам.

```csharp
public AlternateView UpdateAppointment()
```

### Возвращаемое значение

Объект [`AlternateView`](../../../aspose.email/alternateview/) с данными iCalendar (text/calendar) для добавления в [`MailMessage`](../../../aspose.email/mailmessage/).

## Замечания

Обновление получает номер последовательности 1. Используйте перегрузку с номером последовательности, чтобы задать его явно.

### См. также

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## UpdateAppointment(int) {#updateappointment_1}

Создает обновление этой встречи с указанным номером последовательности.

```csharp
public AlternateView UpdateAppointment(int seqId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| seqId | Int32 | Номер последовательности для записи (свойство iCalendar SEQUENCE). |

### Возвращаемое значение

Объект [`AlternateView`](../../../aspose.email/alternateview/) с данными iCalendar (text/calendar) для добавления в [`MailMessage`](../../../aspose.email/mailmessage/).

### См. также

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


