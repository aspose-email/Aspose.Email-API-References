---
title: "Appointment.RequestApointment"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Appointment. Создаёт запрос на встречу для этой встречи с указанным iCalendar METHOD."
type: docs
weight: 360
url: /ru/net/aspose.email.calendar/appointment/requestapointment/
---
## RequestApointment(AppointmentMethodType) {#requestapointment_1}

Создает запрос на встречу для этой встречи с указанным iCalendar METHOD.

```csharp
public AlternateView RequestApointment(AppointmentMethodType methodType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| methodType | AppointmentMethodType | iCalendar METHOD, который следует использовать, например `AppointmentMethodType.Request`. |

### Возвращаемое значение

Объект [`AlternateView`](../../../aspose.email/alternateview/) с данными iCalendar (text/calendar) для добавления в [`MailMessage`](../../../aspose.email/mailmessage/).

### См. также

* class [AlternateView](../../../aspose.email/alternateview/)
* enum [AppointmentMethodType](../../appointmentmethodtype/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## RequestApointment() {#requestapointment}

Создает запрос на встречу для этой встречи, с METHOD, установленным в `MethodType` и номером последовательности 0.

```csharp
public AlternateView RequestApointment()
```

### Возвращаемое значение

Объект [`AlternateView`](../../../aspose.email/alternateview/) с данными iCalendar (text/calendar) для добавления в [`MailMessage`](../../../aspose.email/mailmessage/).

### См. также

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## RequestApointment(int) {#requestapointment_2}

Создает запрос на встречу для этой встречи с указанным номером последовательности.

```csharp
public AlternateView RequestApointment(int seqId)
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


