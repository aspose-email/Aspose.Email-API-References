---
title: "IAsyncImapClient.SetQuotaAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。设置配额信息"
type: docs
weight: 350
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/setquotaasync/
---
## IAsyncImapClient.SetQuotaAsync method

设置配额信息

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, 
    int resourceLimit, IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| quotaRootName | 字符串 | 配额根名称 |
| resourceName | Int32 | 资源名称 |
| resourceLimit | IConnection | 资源限制 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

配额信息

### 另请参见

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


