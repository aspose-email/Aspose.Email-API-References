---
title: "IAsyncPop3Client.ListMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。列出消息"
type: docs
weight: 130
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/listmessagesasync/
---
## IAsyncPop3Client.ListMessagesAsync method

列出消息。

```csharp
public Task<Pop3MessageInfoCollection> ListMessagesAsync(
    Pop3ListFields fields = Pop3ListFields.Main, bool closeTransaction = false, 
    MailQuery query = null, IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Pop3ListFields | 与服务器的连接 |
| 字段 | 布尔 | 我们想获取的字段 |
| closeTransaction | MailQuery | 指示在检索列表之前是否必须关闭当前事务。 |
| query | IConnection | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 对象。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [Pop3MessageInfoCollection](../../pop3messageinfocollection/)
* enum [Pop3ListFields](../../pop3listfields/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


