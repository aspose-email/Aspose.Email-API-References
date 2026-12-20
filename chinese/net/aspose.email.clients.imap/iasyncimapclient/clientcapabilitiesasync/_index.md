---
title: "IAsyncImapClient.ClientCapabilitiesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。查看更多 https//tools.ietf.org/html/rfc5161"
type: docs
weight: 60
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/clientcapabilitiesasync/
---
## IAsyncImapClient.ClientCapabilitiesAsync method

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

```csharp
public Task<IEnumerable<string>> ClientCapabilitiesAsync(IEnumerable<string> capabilityNames, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IEnumerable`1 | 与服务器的连接 |
| 令牌 | IConnection | 传播应取消操作的通知。 |
| capabilityNames | CancellationToken | 客户端支持的功能数组 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


