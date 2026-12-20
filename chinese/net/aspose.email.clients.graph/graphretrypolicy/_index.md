---
title: "类 GraphRetryPolicy"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.GraphRetryPolicy 类。为瞬态 Microsoft Graph 响应配置自动重试处理"
type: docs
weight: 14660
url: /zh/net/aspose.email.clients.graph/graphretrypolicy/
---
## GraphRetryPolicy class

配置对瞬时 Microsoft Graph 响应的自动重试处理。

```csharp
public class GraphRetryPolicy
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [GraphRetryPolicy](graphretrypolicy/)() | 初始化 `GraphRetryPolicy` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Default](../../aspose.email.clients.graph/graphretrypolicy/default/) { get; } | 获取默认的 Microsoft Graph 重试策略。 |
| [BaseDelay](../../aspose.email.clients.graph/graphretrypolicy/basedelay/) { get; set; } | 获取或设置在没有 Retry-After 时用于指数退避的基础延迟。 |
| [DelayStrategy](../../aspose.email.clients.graph/graphretrypolicy/delaystrategy/) { get; set; } | 获取或设置延迟策略。 |
| [Enabled](../../aspose.email.clients.graph/graphretrypolicy/enabled/) { get; set; } | 获取或设置指示是否启用自动重试的值。 |
| [MaxDelay](../../aspose.email.clients.graph/graphretrypolicy/maxdelay/) { get; set; } | 获取或设置在没有 Retry-After 时用于指数退避的最大延迟。 |
| [MaxRetryAttempts](../../aspose.email.clients.graph/graphretrypolicy/maxretryattempts/) { get; set; } | 获取或设置初始请求之后的最大重试次数。 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


