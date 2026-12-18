---
title: "Aspose::Email::Clients::IMultipleServicesTokenProvider::GetAccessToken 方法"
linktitle: "GetAccessToken"
articleTitle: "GetAccessToken"
second_title: "Aspose.Email for C++"
description: "获取 oAuth 访问令牌。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients/imultipleservicestokenprovider/getaccesstoken/
---

## GetAccessToken (1 of 2) {#getaccesstoken_1}

获取 oAuth 访问令牌。

**Returns:** Returns oAuth access token

```cpp
GetAccessToken(bool ignoreExistingToken, System::String service)
```

| 参数 | 描述 |
| --- | --- |
| ignoreExistingToken | 如果 ignoreExistingToken 为 true，则从服务器请求新令牌。否则行为取决于令牌是否存在。如果令牌存在且其过期日期未过期，则返回当前令牌；否则从服务器请求新令牌。 |
| 服务 | 此访问令牌适用的服务。 |

---

## GetAccessToken (2 of 2) {#getaccesstoken_2}

获取 oAuth 访问令牌。如果令牌存在且其过期日期未过期，则返回当前令牌；否则从服务器请求新令牌。

**Returns:** Returns oAuth access token

```cpp
GetAccessToken(System::String service)
```

| 参数 | 描述 |
| --- | --- |
| 服务 | 此访问令牌适用的服务。 |

