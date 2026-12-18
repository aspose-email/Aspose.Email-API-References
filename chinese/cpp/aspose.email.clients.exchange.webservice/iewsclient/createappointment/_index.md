---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateAppointment 方法"
linktitle: "CreateAppointment"
articleTitle: "CreateAppointment"
second_title: "Aspose.Email for C++"
description: "创建约会。"
type: docs
weight: 120
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/createappointment/
---

## CreateAppointment (1 of 3) {#createappointment_1}

创建约会。

**Returns:** Returns appointment UID

```cpp
CreateAppointment(System::SharedPtr < Calendar::Appointment > appointment)
```

| 参数 | 描述 |
| --- | --- |
| 约会 | 日历约会。 |

---

## CreateAppointment (2 of 3) {#createappointment_2}

创建约会。

**Returns:** Returns appointment UID

```cpp
CreateAppointment(System::SharedPtr < Calendar::Appointment > appointment, System::String folderUri)
```

| 参数 | 描述 |
| --- | --- |
| 约会 | 日历约会。 |
| folderUri | 约会父文件夹的 URI。 |

---

## CreateAppointment (3 of 3) {#createappointment_3}

创建约会。

**Returns:** Returns PidLidGlobalObjectId as base64 string

```cpp
CreateAppointment(System::SharedPtr < Mapi::MapiCalendar > appointment, System::String folderUri, bool suppressInvitations)
```

| 参数 | 描述 |
| --- | --- |
| 约会 | 日历约会。 |
| folderUri | 约会父文件夹的 URI。 |
| suppressInvitations | 如果为 true，邀请将不会发送给与会者。 |

