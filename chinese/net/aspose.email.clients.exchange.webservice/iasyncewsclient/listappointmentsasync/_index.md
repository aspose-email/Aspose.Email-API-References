---
title: "IAsyncEwsClient.ListAppointmentsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。检索指定日历文件夹的约会列表"
type: docs
weight: 400
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsasync/
---
## IAsyncEwsClient.ListAppointmentsAsync method

检索指定日历文件夹的约会列表

```csharp
public Task<Appointment[]> ListAppointmentsAsync(string folderUri, MailQuery query, bool recursive, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于搜索约会的文件夹。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示约会搜索条件。 |
| 递归 | 布尔 | 指示是否进行递归列出。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回约会数组

### 另请参见

* class [Appointment](../../../aspose.email.calendar/appointment/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


