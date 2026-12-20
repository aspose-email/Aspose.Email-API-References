---
title: "IAsyncEwsClient.FetchMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。获取指定的消息"
type: docs
weight: 270
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchmessagesasync/
---
## IAsyncEwsClient.FetchMessagesAsync method

获取指定的消息。

```csharp
public Task<MailMessageCollection> FetchMessagesAsync(IEnumerable<string> uris, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | IEnumerable`1 | 包含要检索的消息 URI 的 IEnumerable |
| extendedProperties | IEnumerable`1 | 扩展属性的枚举 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

包含已获取消息的 [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* 为 `null` |

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


