---
title: "IEWSClient.FetchAppointment"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Получает указанную встречу с сервера."
type: docs
weight: 710
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/
---
## FetchAppointment(string) {#fetchappointment}

Получить указанную встречу с сервера.

```csharp
public Appointment FetchAppointment(string appointmentUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| appointmentUri | String | URI встречи, которую нужно получить. |

### Возвращаемое значение

Полученная [`Appointment`](../../../aspose.email.calendar/appointment/).

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* равно `null` или `empty`. |

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAppointment(string, string) {#fetchappointment_1}

Получить указанную встречу с сервера.

```csharp
public Appointment FetchAppointment(string appointmentUri, string folderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| appointmentUri | String | URI встречи, которую нужно получить. |
| folderUri | String | URI родительской папки встреч. |

### Возвращаемое значение

Полученная [`Appointment`](../../../aspose.email.calendar/appointment/).

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* равно `null` или `empty`. |

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


