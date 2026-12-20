---
title: "类 HttpProxy"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.HttpProxy 类。HTTP 代理客户端"
type: docs
weight: 14910
url: /zh/net/aspose.email.clients/httpproxy/
---
## HttpProxy class

HTTP 代理客户端。

```csharp
public class HttpProxy : Proxy, IWebProxy
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [HttpProxy](httpproxy/#constructor)(string, int) | 初始化 `HttpProxy` 类的新实例，以在无需身份验证的情况下连接到代理服务器。 |
| [HttpProxy](httpproxy/#constructor_1)(string, int, string, string) | 初始化 `HttpProxy` 类的新实例，以使用指定的用户名和密码连接到代理服务器。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email.clients/proxy/address/) { get; set; } | 代理服务器的域名或 IP 地址 |
| [Credentials](../../aspose.email.clients/httpproxy/credentials/) { get; set; } | 用于向代理服务器提交进行身份验证的凭据。 |
| [Password](../../aspose.email.clients/proxy/password/) { get; set; } | 用于代理身份验证的密码 |
| [Port](../../aspose.email.clients/proxy/port/) { get; set; } | 代理服务器的端口号 |
| [SupportedAuthenticationMethods](../../aspose.email.clients/httpproxy/supportedauthenticationmethods/) { get; set; } | 连接到 HTTP 代理所支持的身份验证方法 |
| [Username](../../aspose.email.clients/proxy/username/) { get; set; } | 用于代理身份验证的用户名 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/proxy/dispose/)() | 释放此实例并请求关闭底层 TCP 连接。 |
| virtual [GetProxy](../../aspose.email.clients/httpproxy/getproxy/)(Uri) | 返回代理的 URI。 |
| [GetStream](../../aspose.email.clients/proxy/getstream/)(string, int) | 返回已配置的网络流，以通过代理服务器将数据传输到所需的主机。 |
| virtual [IsBypassed](../../aspose.email.clients/httpproxy/isbypassed/)(Uri) | 指示不应对指定的主机使用代理。 |
| override [SetUpStream](../../aspose.email.clients/httpproxy/setupstream/)(Stream, string, int) | 配置代理服务器以将数据传输到目标主机。 |

### 另请参见

* class [Proxy](../proxy/)
* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


