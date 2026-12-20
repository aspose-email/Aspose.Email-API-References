---
title: "类 Proxy"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Proxy 类。基础代理客户端"
type: docs
weight: 15860
url: /zh/net/aspose.email.clients/proxy/
---
## Proxy class

基础代理客户端。

```csharp
public abstract class Proxy : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email.clients/proxy/address/) { get; set; } | 代理服务器的域名或 IP 地址 |
| [Password](../../aspose.email.clients/proxy/password/) { get; set; } | 用于代理身份验证的密码 |
| [Port](../../aspose.email.clients/proxy/port/) { get; set; } | 代理服务器的端口号 |
| [Username](../../aspose.email.clients/proxy/username/) { get; set; } | 用于代理身份验证的用户名 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/proxy/dispose/)() | 释放此实例并请求关闭底层 TCP 连接。 |
| [GetStream](../../aspose.email.clients/proxy/getstream/)(string, int) | 返回已配置的网络流，以通过代理服务器将数据传输到所需的主机。 |
| abstract [SetUpStream](../../aspose.email.clients/proxy/setupstream/)(Stream, string, int) | 配置代理服务器以将数据传输到目标主机。 |

### 另请参见

* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


