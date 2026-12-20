---
title: "IEWSClient.FetchAppointment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient方法。从服务器获取指定的约会"
type: docs
weight: 710
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/
---
## FetchAppointment(string) {#fetchappointment}

从服务器获取指定的约会。

```csharp
public Appointment FetchAppointment(string appointmentUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointmentUri | 字符串 | 要获取的约会的uri。 |

### 返回值

已获取的[`Appointment`](../../../aspose.email.calendar/appointment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* 为 `null` 或 `empty`。 |

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchAppointment(string, string) {#fetchappointment_1}

从服务器获取指定的约会。

```csharp
public Appointment FetchAppointment(string appointmentUri, string folderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointmentUri | 字符串 | 要获取的约会的uri。 |
| folderUri | 字符串 | 约会父文件夹的 URI。 |

### 返回值

已获取的[`Appointment`](../../../aspose.email.calendar/appointment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* 为 `null` 或 `empty`。 |

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


