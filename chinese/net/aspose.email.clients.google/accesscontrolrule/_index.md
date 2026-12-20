---
title: "类 AccessControlRule"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.AccessControlRule 类。访问控制规则"
type: docs
weight: 14180
url: /zh/net/aspose.email.clients.google/accesscontrolrule/
---
## AccessControlRule class

访问控制规则。

```csharp
public class AccessControlRule : BaseDataObject
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AccessControlRule](accesscontrolrule/#constructor)() | 初始化 AccessControlRule 类的新实例。 |
| [AccessControlRule](accesscontrolrule/#constructor_1)(AclScope, AccessRole) | 初始化 AccessControlRule 类的新实例。 |
| [AccessControlRule](accesscontrolrule/#constructor_2)(string, AclScope, AccessRole) | 初始化 AccessControlRule 类的新实例。 |
| [AccessControlRule](accesscontrolrule/#constructor_3)(string, string, AclScope, AccessRole) | 初始化 AccessControlRule 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [ETag](../../aspose.email.clients.google/basedataobject/etag/) { get; set; } | ETag（实体标签）是 HTTP 提供的用于网页缓存验证的多种机制之一，它允许客户端进行条件请求。这使缓存更高效，节省带宽，因为如果内容未改变，Web 服务器无需发送完整响应。ETag 还可用于乐观并发控制，以帮助防止对同一资源的同时更新相互覆盖。 |
| virtual [Id](../../aspose.email.clients.google/basedataobject/id/) { get; set; } | 资源的标识符。 |
| virtual [Kind](../../aspose.email.clients.google/basedataobject/kind/) { get; } | 资源的类型 |
| [Role](../../aspose.email.clients.google/accesscontrolrule/role/) { get; set; } | 分配给范围的角色。 |
| [Scope](../../aspose.email.clients.google/accesscontrolrule/scope/) { get; set; } | 规则的范围。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.clients.google/accesscontrolrule/tostring/)() | 返回表示对象实例的字符串。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [AccessControlRuleKind](../../aspose.email.clients.google/accesscontrolrule/accesscontrolrulekind/) | 资源类型（"calendar#calendar"）。 |

### 另请参见

* class [BaseDataObject](../basedataobject/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


