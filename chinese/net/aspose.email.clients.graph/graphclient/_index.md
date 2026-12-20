---
title: "类 GraphClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.GraphClient 类。通过使用 REST API 提供对 MS Graph 的访问"
type: docs
weight: 14620
url: /zh/net/aspose.email.clients.graph/graphclient/
---
## GraphClient class

通过使用 REST API 提供对 MS Graph 的访问。

```csharp
public abstract class GraphClient : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [EndPoint](../../aspose.email.clients.graph/graphclient/endpoint/) { get; set; } | 获取或设置 Microsoft Graph REST API 端点。如果未指定，默认值为 "https://graph.microsoft.com"。 |
| virtual [MultipleServicesTokenProvider](../../aspose.email.clients.graph/graphclient/multipleservicestokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |
| virtual [Proxy](../../aspose.email.clients.graph/graphclient/proxy/) { get; set; } | 获取或设置用于代理访问 Exchange 服务器的数据。 |
| virtual [Resource](../../aspose.email.clients.graph/graphclient/resource/) { get; set; } | 获取或设置资源类型。 |
| virtual [ResourceId](../../aspose.email.clients.graph/graphclient/resourceid/) { get; set; } | 获取或设置资源 ID。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
| virtual [RetryPolicy](../../aspose.email.clients.graph/graphclient/retrypolicy/) { get; set; } | 获取或设置用于 Microsoft Graph 429 和 503 响应的重试策略。 |
| virtual [TenantId](../../aspose.email.clients.graph/graphclient/tenantid/) { get; set; } | 获取或设置租户标识符 |
| virtual [Timeout](../../aspose.email.clients.graph/graphclient/timeout/) { get; set; } | 获取或设置操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| virtual [TokenProvider](../../aspose.email.clients.graph/graphclient/tokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.graph/graphclient/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| static [GetClient](../../aspose.email.clients.graph/graphclient/getclient/#getclient)(IMultipleServicesTokenProvider, string) | 初始化基于 `GraphClient` 的类的新实例 |
| static [GetClient](../../aspose.email.clients.graph/graphclient/getclient/#getclient_1)(ITokenProvider, string) | 初始化基于 `GraphClient` 的类的新实例 |
| static [GetClientAsync](../../aspose.email.clients.graph/graphclient/getclientasync/#getclientasync)(IMultipleServicesTokenProvider, string) | 初始化基于 `GraphClient` 的类的新实例 |
| static [GetClientAsync](../../aspose.email.clients.graph/graphclient/getclientasync/#getclientasync_1)(ITokenProvider, string) | 初始化基于 `GraphClient` 的类的新实例 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


