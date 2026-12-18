---
title: "Aspose::Email::Clients::TokenProvider::TokenProvider 构造函数"
linktitle: "TokenProvider"
articleTitle: "TokenProvider"
second_title: "Aspose.Email for C++"
description: "初始化 TokenProvider 类的新实例"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients/tokenprovider/tokenprovider/
---

## TokenProvider (1 of 4) {#tokenprovider_1}

初始化 TokenProvider 类的新实例

**Returns:** Aspose::Email::Clients::

```cpp
TokenProvider(System::String requestUrl, System::String clientId, System::String clientSecret, System::String refreshToken)
```

| 参数 | 描述 |
| --- | --- |
| requestUrl | 获取访问令牌的 URL。 |
| clientId | 在应用程序注册期间从 Microsoft 帐户开发者中心获取的 client ID。 |
| clientSecret | 在应用程序注册期间获取的客户端密钥。 |
| refreshToken | OAuth 2.0 刷新令牌 |

---

## TokenProvider (2 of 4) {#tokenprovider_2}

初始化 TokenProvider 类的新实例

**Returns:** Aspose::Email::Clients::

```cpp
TokenProvider(System::String requestUrl, System::String clientId, System::String clientSecret, System::String refreshToken, System::String login, System::String password)
```

| 参数 | 描述 |
| --- | --- |
| requestUrl | 获取访问令牌的 URL。 |
| clientId | 在应用程序注册期间从 Microsoft 帐户开发者中心获取的 client ID。 |
| clientSecret | 在应用程序注册期间获取的客户端密钥。 |
| refreshToken | OAuth 2.0 刷新令牌 |
| login | login 用于基本授权 |
| 密码 | password 用于基本授权 |

---

## TokenProvider (3 of 4) {#tokenprovider_3}

初始化 TokenProvider 类的新实例

**Returns:** Aspose::Email::Clients::

```cpp
TokenProvider(System::String requestUrl, System::String clientId, System::String clientSecret, System::String refreshToken, System::String login, System::String password, System::ArrayPtr< System::Collections::Generic::KeyValuePair< System::String, System::String >> extraParameters)
```

| 参数 | 描述 |
| --- | --- |
| requestUrl | 获取访问令牌的 URL。 |
| clientId | 在应用程序注册期间从 Microsoft 帐户开发者中心获取的 client ID。 |
| clientSecret | 在应用程序注册期间获取的客户端密钥。 |
| refreshToken | OAuth 2.0 刷新令牌 |
| login | login 用于基本授权 |
| 密码 | password 用于基本授权 |
| extraParameters |  |

---

## TokenProvider (4 of 4) {#tokenprovider_4}

初始化 TokenProvider 类的新实例

**Returns:** Aspose::Email::Clients::

```cpp
TokenProvider(System::String requestUrl, System::String clientId, System::String clientSecret, System::String refreshToken, System::ArrayPtr< System::Collections::Generic::KeyValuePair< System::String, System::String >> extraParameters)
```

| 参数 | 描述 |
| --- | --- |
| requestUrl | 获取访问令牌的 URL。 |
| clientId | 在应用程序注册期间从 Microsoft 帐户开发者中心获取的 client ID。 |
| clientSecret | 在应用程序注册期间获取的客户端密钥。 |
| refreshToken | OAuth 2.0 刷新令牌 |
| extraParameters |  |

