---
title: "IAsyncEwsClient.FetchTaskAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。获取指定任务"
type: docs
weight: 280
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchtaskasync/
---
## IAsyncEwsClient.FetchTaskAsync method

获取指定的任务。

```csharp
public Task<ExchangeTask> FetchTaskAsync(string taskUri, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskUri | 字符串 | 任务 URI。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

获取的[`ExchangeTask`](../../exchangetask/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *taskUri* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeTask](../../exchangetask/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


