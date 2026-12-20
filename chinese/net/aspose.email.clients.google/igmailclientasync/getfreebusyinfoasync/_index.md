---
title: "IGmailClientAsync.GetFreebusyInfoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步检索指定查询的空闲/忙碌信息。"
type: docs
weight: 300
url: /zh/net/aspose.email.clients.google/igmailclientasync/getfreebusyinfoasync/
---
## IGmailClientAsync.GetFreebusyInfoAsync method

异步检索指定查询的空闲/忙碌信息。

```csharp
public Task<FreebusyResponse> GetFreebusyInfoAsync(FreebusyQuery query, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 查询 | FreebusyQuery | 空闲/忙碌查询。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`FreebusyResponse`](../../freebusyresponse/)。

### 另请参见

* class [FreebusyResponse](../../freebusyresponse/)
* class [FreebusyQuery](../../freebusyquery/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


