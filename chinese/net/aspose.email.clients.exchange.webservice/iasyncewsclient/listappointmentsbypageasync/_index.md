---
title: "IAsyncEwsClient.ListAppointmentsByPageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。检索指定日历文件夹的约会页面。"
type: docs
weight: 410
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listappointmentsbypageasync/
---
## IAsyncEwsClient.ListAppointmentsByPageAsync method

检索指定日历文件夹的约会页面

```csharp
public Task<AppointmentPageInfo> ListAppointmentsByPageAsync(string folderUri, MailQuery query, 
    int itemsPerPage, int itemOffset, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于搜索约会的文件夹。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示约会搜索条件。 |
| itemsPerPage | Int32 | 页面中的项目数量。 |
| itemOffset | Int32 | 视图中下一个项目的偏移量 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回包含约会的页面

### 另请参见

* class [AppointmentPageInfo](../../../aspose.email.clients.exchange/appointmentpageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


