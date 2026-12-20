---
title: "IAsyncEwsClient.FetchAppointmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。从服务器获取指定的约会"
type: docs
weight: 220
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchappointmentasync/
---
## IAsyncEwsClient.FetchAppointmentAsync method

从服务器获取指定的约会。

```csharp
public Task<Appointment> FetchAppointmentAsync(string appointmentUri, string folderUri, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointmentUri | 字符串 | 要获取的约会的uri。 |
| folderUri | 字符串 | 约会父文件夹的 URI。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

已获取的[`Appointment`](../../../aspose.email.calendar/appointment/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *appointmentUri* 为 `null` 或 `empty`。 |

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


