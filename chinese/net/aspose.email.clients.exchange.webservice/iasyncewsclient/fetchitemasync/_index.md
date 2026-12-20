---
title: "IAsyncEwsClient.FetchItemAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。检索带有附件的完整项目"
type: docs
weight: 250
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchitemasync/
---
## IAsyncEwsClient.FetchItemAsync method

检索带有附件的完整项目。

```csharp
public Task<MapiMessage> FetchItemAsync(string uri, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | 字符串 | 项目的 URI。 |
| extendedProperties | IEnumerable`1 | 指定要检索的属性。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

[`MapiMessage`](../../../aspose.email.mapi/mapimessage/) object.

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 项目 URI 为 null 或为空。 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


