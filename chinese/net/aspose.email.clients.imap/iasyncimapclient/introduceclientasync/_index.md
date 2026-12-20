---
title: "IAsyncImapClient.IntroduceClientAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。向服务器介绍客户端信息"
type: docs
weight: 210
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/introduceclientasync/
---
## IAsyncImapClient.IntroduceClientAsync method

向服务器介绍客户端信息。

```csharp
public Task<ImapIdentificationInfo> IntroduceClientAsync(
    ImapIdentificationInfo clientIdentificationInfo, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | ImapIdentificationInfo | 与服务器的连接 |
| clientIdentificationInfo | IConnection | 客户端标识信息 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

返回服务器标识信息

### 另请参见

* class [ImapIdentificationInfo](../../imapidentificationinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


