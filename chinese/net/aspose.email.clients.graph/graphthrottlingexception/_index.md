---
title: "类 GraphThrottlingException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.GraphThrottlingException 类。表示 Microsoft Graph 的限流或瞬态服务响应"
type: docs
weight: 14670
url: /zh/net/aspose.email.clients.graph/graphthrottlingexception/
---
## GraphThrottlingException class

表示 Microsoft Graph 的限流或瞬时服务响应。

```csharp
public class GraphThrottlingException : Exception
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [GraphThrottlingException](graphthrottlingexception/)(HttpStatusCode, string, TimeSpan?, int, WebHeaderCollection, string) | 初始化 `GraphThrottlingException` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ClientRequestId](../../aspose.email.clients.graph/graphthrottlingexception/clientrequestid/) { get; } | 获取客户端请求标识符（如果存在）。 |
| [Headers](../../aspose.email.clients.graph/graphthrottlingexception/headers/) { get; } | 获取从限流响应中捕获的响应标头。 |
| [RequestId](../../aspose.email.clients.graph/graphthrottlingexception/requestid/) { get; } | 获取 Microsoft Graph 请求标识符（如果存在）。 |
| [RetryAfter](../../aspose.email.clients.graph/graphthrottlingexception/retryafter/) { get; } | 获取 Microsoft Graph 返回的 Retry-After 值（如果存在）。 |
| [RetryAfterHeader](../../aspose.email.clients.graph/graphthrottlingexception/retryafterheader/) { get; } | 获取 Microsoft Graph 返回的原始 Retry-After 头部值（如果存在）。 |
| [RetryAttempts](../../aspose.email.clients.graph/graphthrottlingexception/retryattempts/) { get; } | 获取在抛出异常之前已执行的重试次数。 |
| [StatusCode](../../aspose.email.clients.graph/graphthrottlingexception/statuscode/) { get; } | 获取 Microsoft Graph 返回的 HTTP 状态码。 |
| [StatusDescription](../../aspose.email.clients.graph/graphthrottlingexception/statusdescription/) { get; } | 获取 Microsoft Graph 返回的 HTTP 状态描述。 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


