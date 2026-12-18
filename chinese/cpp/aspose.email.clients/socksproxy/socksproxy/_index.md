---
title: "Aspose::Email::Clients::SocksProxy::SocksProxy 构造函数"
linktitle: "SocksProxy"
articleTitle: "SocksProxy"
second_title: "Aspose.Email for C++"
description: "初始化 SocksProxy 类的新实例，以在无身份验证的情况下连接到 SOCKS4 服务器。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients/socksproxy/socksproxy/
---

## SocksProxy (1 of 4) {#socksproxy_1}

初始化 SocksProxy 类的新实例，以在无身份验证的情况下连接到 SOCKS4 服务器。

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port)
```

| 参数 | 描述 |
| --- | --- |
| 地址 | 代理的域名或 IP 地址 |
| 端口 | 代理的端口号 |

---

## SocksProxy (2 of 4) {#socksproxy_2}

初始化 SocksProxy 类的新实例，以在无认证的情况下连接到 SOCKS4 或 SOCKS5 服务器。

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port, SocksVersion version)
```

| 参数 | 描述 |
| --- | --- |
| 地址 | 代理的域名或 IP 地址 |
| 端口 | 代理的端口号 |
| version | 所需的 SOCKS 服务器版本。 |

---

## SocksProxy (3 of 4) {#socksproxy_3}

初始化 SocksProxy 类的新实例，以在无身份验证的情况下连接到 SOCKS4 服务器。

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port, System::String userID)
```

| 参数 | 描述 |
| --- | --- |
| 地址 | 代理的域名或 IP 地址 |
| 端口 | 代理的端口号 |
| userID | Socks4 标识协议 (RFC 1413) 的 UserID |

---

## SocksProxy (4 of 4) {#socksproxy_4}

初始化 SocksProxy 类的新实例，以使用定义的用户名和密码连接到 SOCKS5 服务器。

**Returns:** Aspose::Email::Clients::

```cpp
SocksProxy(System::String address, int32_t port, System::String username, System::String password)
```

| 参数 | 描述 |
| --- | --- |
| 地址 | 代理的域名或 IP 地址 |
| 端口 | 代理的端口号 |
| 用户名 | 用于认证的用户名 |
| 密码 | 用于身份验证的密码 |

