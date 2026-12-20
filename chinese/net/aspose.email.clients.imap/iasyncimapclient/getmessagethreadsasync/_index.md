---
title: "IAsyncImapClient.GetMessageThreadsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。获取消息线程"
type: docs
weight: 170
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/getmessagethreadsasync/
---
## IAsyncImapClient.GetMessageThreadsAsync method

获取邮件线程。

```csharp
public Task<IEnumerable<MessageThreadResult>> GetMessageThreadsAsync(
    BaseSearchConditions conditions, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | BaseSearchConditions | 与服务器的连接 |
| 条件 | IConnection | 线程条件。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件线程

### 另请参见

* class [MessageThreadResult](../../messagethreadresult/)
* class [BaseSearchConditions](../../basesearchconditions/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


