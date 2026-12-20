---
title: "IAsyncEwsClient.SetReadFlagAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。将指定的消息标记为已读"
type: docs
weight: 630
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setreadflagasync/
---
## IAsyncEwsClient.SetReadFlagAsync method

将指定的消息标记为已读。

```csharp
public Task SetReadFlagAsync(string messageUri, bool isRead = true, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息 URI。 |
| isRead | 布尔 | 指示消息是否已读取的值 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为 `null` 或 `empty`。 |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


