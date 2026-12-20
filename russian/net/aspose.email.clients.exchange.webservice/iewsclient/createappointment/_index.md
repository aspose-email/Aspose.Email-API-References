---
title: "IEWSClient.CreateAppointment"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Создаёт встречу"
type: docs
weight: 460
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/createappointment/
---
## CreateAppointment(Appointment) {#createappointment}

Создает встречу.

```csharp
public string CreateAppointment(Appointment appointment)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| встреча | Встреча | Календарная встреча. |

### Возвращаемое значение

Возвращает UID встречи

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateAppointment(Appointment, string) {#createappointment_1}

Создает встречу.

```csharp
public string CreateAppointment(Appointment appointment, string folderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| встреча | Встреча | Календарная встреча. |
| folderUri | String | URI родительской папки встреч. |

### Возвращаемое значение

Возвращает UID встречи

### См. также

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateAppointment(MapiCalendar, string, bool) {#createappointment_2}

Создает встречу.

```csharp
public string CreateAppointment(MapiCalendar appointment, string folderUri, 
    bool suppressInvitations)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| встреча | MapiCalendar | Календарная встреча. |
| folderUri | String | URI родительской папки встреч. |
| suppressInvitations | Boolean | Если true, приглашения не будут отправлены участникам. |

### Возвращаемое значение

Возвращает PidLidGlobalObjectId в виде строки base64

### См. также

* class [MapiCalendar](../../../aspose.email.mapi/mapicalendar/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


