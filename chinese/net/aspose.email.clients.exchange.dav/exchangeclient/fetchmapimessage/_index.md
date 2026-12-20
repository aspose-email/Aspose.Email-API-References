---
title: "ExchangeClient.FetchMapiMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。获取具有指定 URI 的 MAPI 消息"
type: docs
weight: 170
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/fetchmapimessage/
---
## ExchangeClient.FetchMapiMessage method

获取具有指定 URI 的 MAPI 消息。

```csharp
public MapiMessage FetchMapiMessage(string messageUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息 URI。 |

### 返回值

一个 [`MapiMessage`](../../../aspose.email.mapi/mapimessage/) 对象包含该消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* 为 null |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为空字符串 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


