---
title: "枚举 GraphRetryDelayStrategy"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.GraphRetryDelayStrategy 枚举。指定如何为瞬态 Microsoft Graph 响应计算重试延迟"
type: docs
weight: 14650
url: /zh/net/aspose.email.clients.graph/graphretrydelaystrategy/
---
## GraphRetryDelayStrategy enumeration

指定如何计算瞬时 Microsoft Graph 响应的重试延迟。

```csharp
public enum GraphRetryDelayStrategy
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| RetryAfterThenExponentialBackoffWithJitter | `0` | 当 Microsoft Graph 提供 Retry-After 时使用它，否则回退到带抖动的指数退避。 |
| RetryAfterOnly | `1` | 仅使用 Retry-After。如果响应中不包含 Retry-After，则不会重试请求。 |
| ExponentialBackoffWithJitter | `2` | 始终使用带抖动的指数退避。 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


