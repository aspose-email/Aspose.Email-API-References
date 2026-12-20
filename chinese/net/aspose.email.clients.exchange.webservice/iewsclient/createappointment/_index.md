---
title: "IEWSClient.CreateAppointment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。创建约会"
type: docs
weight: 460
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/createappointment/
---
## CreateAppointment(Appointment) {#createappointment}

创建约会。

```csharp
public string CreateAppointment(Appointment appointment)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 约会 | 约会 | 日历约会。 |

### 返回值

返回约会 UID

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateAppointment(Appointment, string) {#createappointment_1}

创建约会。

```csharp
public string CreateAppointment(Appointment appointment, string folderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 约会 | 约会 | 日历约会。 |
| folderUri | 字符串 | 约会父文件夹的 URI。 |

### 返回值

返回约会 UID

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreateAppointment(MapiCalendar, string, bool) {#createappointment_2}

创建约会。

```csharp
public string CreateAppointment(MapiCalendar appointment, string folderUri, 
    bool suppressInvitations)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 约会 | MapiCalendar | 日历约会。 |
| folderUri | 字符串 | 约会父文件夹的 URI。 |
| suppressInvitations | 布尔 | 如果为 true，则不会向与会者发送邀请。 |

### 返回值

返回 PidLidGlobalObjectId 的 base64 字符串

### 另请参见

* class [MapiCalendar](../../../aspose.email.mapi/mapicalendar/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


