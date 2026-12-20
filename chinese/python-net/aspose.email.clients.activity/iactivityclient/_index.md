---
title: "IActivityClient"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 130
url: /zh/python-net/aspose.email.clients.activity/iactivityclient/
---

## IActivityClient class

表示 Exchange REST 客户端的接口。

IActivityClient 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| multiple_services_token_provider | 获取或设置一个用于检索 OAuth 访问令牌的对象。 |
| token_provider | 获取或设置一个用于检索 OAuth 访问令牌的对象。 |
| timeout | 获取或设置操作超时前等待的毫秒数。<br/>            默认值为 100,000 毫秒（100 秒）。 |
| tenant_id | 获取或设置租户标识符 |
| resource_id | 获取或设置资源 ID。<br/>            例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| list_content(content_type) |  |
| list_content(content_type, start_time, end_time) |  |
| list_friendly_names() |  |
| list_subscriptions() |  |
| start_subscription(content_type, webhook) |  |
| stop_subscription(content_type) |  |
| fetch_content(content_id) |  |

### 另请参阅

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

