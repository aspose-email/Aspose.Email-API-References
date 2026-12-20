---
title: "IAsyncEwsClient.CreateTaskAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。在指定文件夹中创建给定任务"
type: docs
weight: 140
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createtaskasync/
---
## IAsyncEwsClient.CreateTaskAsync method

在指定文件夹中创建给定的任务。

```csharp
public Task<string> CreateTaskAsync(ExchangeTask task, string folder = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | ExchangeTask | 要创建的任务。 |
| folder | String | 应创建任务的文件夹。默认使用文件夹 [`TasksUri`](../../../aspose.email.clients.exchange/exchangemailboxinfo/tasksuri/)。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *task* 为 `null`。 |

### 另请参见

* class [ExchangeTask](../../exchangetask/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


