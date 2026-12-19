---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateAppointment метод"
linktitle: "CreateAppointment"
articleTitle: "CreateAppointment"
second_title: "Aspose.Email for C++"
description: "Создает встречу."
type: docs
weight: 120
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/createappointment/
---

## CreateAppointment (1 of 3) {#createappointment_1}

Создает встречу.

**Returns:** Returns appointment UID

```cpp
CreateAppointment(System::SharedPtr < Calendar::Appointment > appointment)
```

| Параметр | Описание |
| --- | --- |
| встреча | Календарное событие. |

---

## CreateAppointment (2 of 3) {#createappointment_2}

Создает встречу.

**Returns:** Returns appointment UID

```cpp
CreateAppointment(System::SharedPtr < Calendar::Appointment > appointment, System::String folderUri)
```

| Параметр | Описание |
| --- | --- |
| встреча | Календарное событие. |
| folderUri | URI родительской папки встреч. |

---

## CreateAppointment (3 of 3) {#createappointment_3}

Создает встречу.

**Returns:** Returns PidLidGlobalObjectId as base64 string

```cpp
CreateAppointment(System::SharedPtr < Mapi::MapiCalendar > appointment, System::String folderUri, bool suppressInvitations)
```

| Параметр | Описание |
| --- | --- |
| встреча | Календарное событие. |
| folderUri | URI родительской папки встреч. |
| suppressInvitations | Если true, приглашения не будут отправлены участникам. |

