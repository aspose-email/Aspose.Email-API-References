---
title: "IAsyncEwsClient.CreateAppointmentAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。创建约会"
type: docs
weight: 90
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createappointmentasync/
---
## IAsyncEwsClient.CreateAppointmentAsync method

创建约会。

```csharp
public Task<string> CreateAppointmentAsync(Appointment appointment, string folderUri = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 约会 | 约会 | 日历约会。 |
| folderUri | 字符串 | 约会父文件夹的 URI。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回约会 UID

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


