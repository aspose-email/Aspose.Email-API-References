---
title: "Appointment.ToMailMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод назначения. Создает электронное сообщение, которое содержит эту запись как запрос на встречу, обновление или отмену."
type: docs
weight: 400
url: /ru/net/aspose.email.calendar/appointment/tomailmessage/
---
## ToMailMessage(AppointmentAction, int) {#tomailmessage_2}

Создает электронное сообщение, которое содержит эту встречу как запрос на встречу, обновление или отмену.

```csharp
public MailMessage ToMailMessage(AppointmentAction action, int seqId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| действие | AppointmentAction | Указывает, запрашивает ли сообщение, обновляет или отменяет встречу. |
| seqId | Int32 | Номер последовательности (свойство iCalendar SEQUENCE): версия события в последовательности обновлений. |

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), содержащий событие в виде альтернативного представления text/calendar.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [AppointmentAction](../../appointmentaction/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## ToMailMessage(AppointmentAction) {#tomailmessage_1}

Создает электронное сообщение, которое содержит эту встречу как запрос на встречу, обновление или отмену.

```csharp
public MailMessage ToMailMessage(AppointmentAction action)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| действие | AppointmentAction | Указывает, запрашивает ли сообщение, обновляет или отменяет встречу. |

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), содержащий событие в виде альтернативного представления text/calendar.

## Замечания

Номер последовательности равен 0 для запроса, 1 для обновления и 2 для отмены.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [AppointmentAction](../../appointmentaction/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## ToMailMessage() {#tomailmessage}

Создает электронное сообщение, которое содержит эту встречу как запрос на встречу.

```csharp
public MailMessage ToMailMessage()
```

### Возвращаемое значение

Объект [`MailMessage`](../../../aspose.email/mailmessage/), содержащий событие в виде альтернативного представления text/calendar.

## Замечания

Значение METHOD берётся из `MethodType`, либо равно REQUEST, когда это `AppointmentMethodType.None`; номер последовательности — 0.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


