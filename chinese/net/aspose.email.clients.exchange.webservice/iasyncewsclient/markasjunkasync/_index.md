---
title: "IAsyncEwsClient.MarkAsJunkAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人"
type: docs
weight: 550
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/markasjunkasync/
---
## IAsyncEwsClient.MarkAsJunkAsync method

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

```csharp
public Task<IEnumerable<string>> MarkAsJunkAsync(IEnumerable<string> messageUris, 
    bool isJunk = true, bool moveItem = false, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUris | IEnumerable`1 | 消息 URI 的枚举 |
| isJunk | 布尔 | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | 布尔 | 指示邮件是否已移动到垃圾邮件文件夹。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

已移动项目的标识符集合

### 异常

| 异常 | 条件 |
| --- | --- |
| [EwsMarkAsJunkException](../../../aspose.email.clients.exchange.webservice.exceptions/ewsmarkasjunkexception/) | 存在失败的项目。 |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


