---
title: "Aspose::Email::Clients::EmailClient::EmailClient 构造函数"
linktitle: "EmailClient"
articleTitle: "EmailClient"
second_title: "Aspose.Email for C++"
description: "初始化 EmailClient 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients/emailclient/emailclient/
---

## EmailClient (1 of 9) {#emailclient_1}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type)
```

| 参数 | 描述 |
| --- | --- |
| type |  |

---

## EmailClient (2 of 9) {#emailclient_2}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机名。 |
| 端口 | 端口号。 |

---

## EmailClient (3 of 9) {#emailclient_3}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机名。 |
| 端口 | 端口号。 |
| securityOptions | 邮件客户端的安全模式。 |

---

## EmailClient (4 of 9) {#emailclient_4}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String password)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机名。 |
| 端口 | 端口号。 |
| 用户名 | 用户名。 |
| 密码 | 账户密码。密码限制由服务器实现定义，客户端连接时遵循。 |

---

## EmailClient (5 of 9) {#emailclient_5}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String password, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机名。 |
| 端口 | 端口号。 |
| 用户名 | 用户名。 |
| 密码 | 账户密码。密码限制由服务器实现定义，客户端连接时遵循。 |
| securityOptions | 邮件客户端的安全模式。 |

---

## EmailClient (6 of 9) {#emailclient_6}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String authInfo, bool useOAuth)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机。 |
| 端口 | 端口。 |
| 用户名 | 用户名。 |
| authInfo | 用户密码或访问令牌的字符串表示。AuthInfo 限制由服务器实现定义，客户端连接时遵循。 |
| useOAuth | 定义是否使用 OAuth 登录服务器 |

---

## EmailClient (7 of 9) {#emailclient_7}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::String authInfo, bool useOAuth, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机。 |
| 端口 | 端口。 |
| 用户名 | 用户名。 |
| authInfo | 用户密码或访问令牌的字符串表示。 |
| useOAuth | 定义是否使用 OAuth 登录服务器 |
| securityOptions | 邮件客户端的安全模式。 |

---

## EmailClient (8 of 9) {#emailclient_8}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::SharedPtr < ITokenProvider > tokenProvider)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机。 |
| 端口 | 端口。 |
| 用户名 | 用户名。 |
| tokenProvider | 用于检索访问令牌的 TokenProvider。 |

---

## EmailClient (9 of 9) {#emailclient_9}

初始化 EmailClient 类的新实例。

**Returns:** Aspose::Email::Clients::

```cpp
EmailClient(System::String type, System::String host, int32_t port, System::String username, System::SharedPtr < ITokenProvider > tokenProvider, Aspose::Email::Clients::SecurityOptions securityOptions)
```

| 参数 | 描述 |
| --- | --- |
| 主机 | 主机。 |
| 端口 | 端口。 |
| 用户名 | 用户名。 |
| tokenProvider | 用于检索访问令牌的 TokenProvider。 |
| securityOptions |  |

