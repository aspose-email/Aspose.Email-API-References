---
title: "Appointment.CancelAppointment"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Appointment. Создает отмену этой встречи iCalendar METHODCANCEL для отправки её участникам"
type: docs
weight: 330
url: /ru/net/aspose.email.calendar/appointment/cancelappointment/
---
## CancelAppointment() {#cancelappointment}

Создаёт отмену этой встречи (iCalendar METHOD:CANCEL) для отправки её участникам.

```csharp
public AlternateView CancelAppointment()
```

### Возвращаемое значение

Объект [`AlternateView`](../../../aspose.email/alternateview/) с данными iCalendar (text/calendar) для добавления в [`MailMessage`](../../../aspose.email/mailmessage/).

## Замечания

Отмена получает номер последовательности 2. Используйте перегрузку с номером последовательности, чтобы задать его явно.

### См. также

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## CancelAppointment(int) {#cancelappointment_1}

Создаёт отмену этой встречи (iCalendar METHOD:CANCEL) с указанным номером последовательности.

```csharp
public AlternateView CancelAppointment(int seqId)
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


