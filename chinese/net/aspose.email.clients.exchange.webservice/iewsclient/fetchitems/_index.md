---
title: "IEWSClient.FetchItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。检索项目"
type: docs
weight: 760
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/fetchitems/
---
## IEWSClient.FetchItems method

检索项目。

```csharp
public IEnumerable<MapiMessage> FetchItems(EwsFetchItems options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | EwsFetchItems | 用于自定义获取方法行为的 [`EwsFetchItems`](../../../aspose.email.clients.exchange.webservice.models/ewsfetchitems/) 选项。 |

### 返回值

[`MapiMessage`](../../../aspose.email.mapi/mapimessage/) object.

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 项目 URI 为 null 或为空。 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [EwsFetchItems](../../../aspose.email.clients.exchange.webservice.models/ewsfetchitems/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


