---
title: "ImapClient.CreateAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。创建 ImapClient 类的新实例"
type: docs
weight: 1330
url: /zh/net/aspose.email.clients.imap/imapclient/createasync/
---
## ImapClient.CreateAsync method

创建 [`ImapClient`](../) 类的新实例

```csharp
public static Task<IAsyncImapClient> CreateAsync(string host, string username, 
    IAsyncTokenProvider asyncTokenProvider, int port = 143, 
    SecurityOptions securityOptions = SecurityOptions.Auto, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | 字符串 | 主机名 |
| 端口 | 字符串 | 端口号 |
| 用户名 | IAsyncTokenProvider | 用户名 |
| asyncTokenProvider | Int32 | 访问令牌提供程序。 |
| 安全选项 | SecurityOptions | 邮件客户端的安全模式 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 另请参见

* interface [IAsyncImapClient](../../iasyncimapclient/)
* interface [IAsyncTokenProvider](../../../aspose.email.clients/iasynctokenprovider/)
* enum [SecurityOptions](../../../aspose.email.clients/securityoptions/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


