---
title: "IAsyncImapClient.SortMessageThreadsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。对消息线程进行排序"
type: docs
weight: 360
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/sortmessagethreadsasync/
---
## IAsyncImapClient.SortMessageThreadsAsync method

对消息线程进行排序。

```csharp
public Task<List<MessageThreadResult>> SortMessageThreadsAsync(SortConditions conditions, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | SortConditions | 与服务器的连接 |
| 条件 | IConnection | 线程条件。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件线程

### 另请参见

* class [MessageThreadResult](../../messagethreadresult/)
* class [SortConditions](../../sortconditions/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


