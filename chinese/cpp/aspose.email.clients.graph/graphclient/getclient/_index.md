---
title: "Aspose::Email::Clients::Graph::GraphClient::GetClient 方法"
linktitle: "GetClient"
articleTitle: "GetClient"
second_title: "Aspose.Email for C++"
description: "初始化基于 GraphClient 的类的新实例。"
type: docs
weight: 120
url: /zh/cpp/aspose.email.clients.graph/graphclient/getclient/
---

## GetClient (1 of 2) {#getclient_1}

初始化基于 GraphClient 的类的新实例。

**Returns:** Returns IGraphClient object

```cpp
GetClient(System::SharedPtr < IMultipleServicesTokenProvider > tokenProvider, System::String tenantId)
```

| 参数 | 描述 |
| --- | --- |
| tokenProvider | 令牌提供程序允许检索 OAuth 访问令牌 |
| tenantId | 租户是组织的表示。它是组织或应用开发者在与 Microsoft 建立关系（例如注册 Azure、Microsoft Intune 或 Microsoft 365）时获得的专用 Azure AD 实例。 |

---

## GetClient (2 of 2) {#getclient_2}

初始化基于 GraphClient 的类的新实例。

**Returns:** Returns IGraphClient object

```cpp
GetClient(System::SharedPtr < ITokenProvider > tokenProvider, System::String tenantId)
```

| 参数 | 描述 |
| --- | --- |
| tokenProvider | 令牌提供程序允许检索 OAuth 访问令牌 |
| tenantId | 租户是组织的表示。它是组织或应用开发者在与 Microsoft 建立关系（例如注册 Azure、Microsoft Intune 或 Microsoft 365）时获得的专用 Azure AD 实例。 |

