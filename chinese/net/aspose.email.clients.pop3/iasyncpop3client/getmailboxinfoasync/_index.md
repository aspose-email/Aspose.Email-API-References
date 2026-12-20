---
title: "IAsyncPop3Client.GetMailboxInfoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。获取邮箱状态信息"
type: docs
weight: 60
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/getmailboxinfoasync/
---
## IAsyncPop3Client.GetMailboxInfoAsync method

获取邮箱状态信息

```csharp
public Task<Pop3MailboxInfo> GetMailboxInfoAsync(bool closeTransaction = false, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 布尔 | 与服务器的连接 |
| closeTransaction | IConnection | 指示在检索列表之前是否必须关闭当前事务。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮箱信息。

### 另请参见

* class [Pop3MailboxInfo](../../pop3mailboxinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


