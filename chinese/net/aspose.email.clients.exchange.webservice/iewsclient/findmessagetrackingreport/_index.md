---
title: "IEWSClient.FindMessageTrackingReport"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。查找符合指定条件的消息"
type: docs
weight: 850
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/findmessagetrackingreport/
---
## IEWSClient.FindMessageTrackingReport method

查找符合指定条件的消息。

```csharp
public MessageTrackingReportInfo[] FindMessageTrackingReport(
    FindMessageTrackingReportOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | FindMessageTrackingReportOptions | 指定搜索条件的选项 |

### 返回值

一个包含[`MessageTrackingReportInfo`](../../messagetrackingreportinfo/)的数组，表示消息跟踪报告信息

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | 当 *options* 为 `null` 时抛出 |

### 另请参见

* class [MessageTrackingReportInfo](../../messagetrackingreportinfo/)
* class [FindMessageTrackingReportOptions](../../findmessagetrackingreportoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


