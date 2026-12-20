---
title: "IAsyncEwsClient.ListTasksAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。检索 Exchange 任务列表"
type: docs
weight: 500
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listtasksasync/
---
## IAsyncEwsClient.ListTasksAsync method

检索 Exchange 任务列表。

```csharp
public Task<TaskCollection> ListTasksAsync(string folder = null, int maxNumberOfItems = 0, 
    MailQuery query = null, bool recursive = false, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 任务文件夹 |
| maxNumberOfItems | Int32 | 最大项目数 |
| 查询 | MailQuery | 邮件查询 |
| 递归 | 布尔 | 递归检索任务 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

任务集合

### 另请参见

* class [TaskCollection](../../../aspose.email.calendar/taskcollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


