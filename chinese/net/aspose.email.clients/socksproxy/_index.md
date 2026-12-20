---
title: "类 SocksProxy"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.SocksProxy 类。SOCKS 代理客户端。协议支持的版本为 SOCKS4 和 SOCKS5"
type: docs
weight: 16020
url: /zh/net/aspose.email.clients/socksproxy/
---
## SocksProxy class

SOCKS 代理客户端。支持的协议版本为 SOCKS4 和 SOCKS5。

```csharp
public class SocksProxy : Proxy
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SocksProxy](socksproxy/#constructor)(string, int) | 初始化 `SocksProxy` 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 服务器。 |
| [SocksProxy](socksproxy/#constructor_1)(string, int, SocksVersion) | 初始化 `SocksProxy` 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 或 SOCKS5 服务器。 |
| [SocksProxy](socksproxy/#constructor_2)(string, int, string) | 初始化 `SocksProxy` 类的新实例，以在不进行身份验证的情况下连接到 SOCKS4 服务器。 |
| [SocksProxy](socksproxy/#constructor_3)(string, int, string, string) | 初始化 `SocksProxy` 类的新实例，以使用已定义的用户名和密码连接到 SOCKS5 服务器。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email.clients/proxy/address/) { get; set; } | 代理服务器的域名或 IP 地址 |
| [Password](../../aspose.email.clients/proxy/password/) { get; set; } | 用于代理身份验证的密码 |
| [Port](../../aspose.email.clients/proxy/port/) { get; set; } | 代理服务器的端口号 |
| [SupportedAuthenticationMethods](../../aspose.email.clients/socksproxy/supportedauthenticationmethods/) { get; set; } | 连接到 SOCKS 服务器的受支持身份验证方法 |
| [Username](../../aspose.email.clients/proxy/username/) { get; set; } | 用于代理身份验证的用户名 |
| [Version](../../aspose.email.clients/socksproxy/version/) { get; set; } | 所需的 SOCKS 服务器版本。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients/proxy/dispose/)() | 释放此实例并请求关闭底层 TCP 连接。 |
| [GetStream](../../aspose.email.clients/proxy/getstream/)(string, int) | 返回已配置的网络流，以通过代理服务器将数据传输到所需的主机。 |
| override [SetUpStream](../../aspose.email.clients/socksproxy/setupstream/)(Stream, string, int) | 配置代理服务器以将数据传输到目标主机。 |

### 另请参见

* class [Proxy](../proxy/)
* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


