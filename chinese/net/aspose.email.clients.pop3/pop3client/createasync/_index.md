---
title: "Pop3Client.CreateAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Pop3Client 方法。创建 Pop3Client 类的新实例"
type: docs
weight: 410
url: /zh/net/aspose.email.clients.pop3/pop3client/createasync/
---
## Pop3Client.CreateAsync method

创建 [`Pop3Client`](../) 类的新实例

```csharp
public static Task<IAsyncPop3Client> CreateAsync(string host, string username, 
    IAsyncTokenProvider asyncTokenProvider, int port = 110, 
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

* interface [IAsyncPop3Client](../../iasyncpop3client/)
* interface [IAsyncTokenProvider](../../../aspose.email.clients/iasynctokenprovider/)
* enum [SecurityOptions](../../../aspose.email.clients/securityoptions/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


