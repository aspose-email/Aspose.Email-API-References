---
title: "类 ActivityClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.ActivityClient 类。通过使用 REST API 提供对 MS Exchange Server Office365 的访问"
type: docs
weight: 950
url: /zh/net/aspose.email.clients.activity/activityclient/
---
## ActivityClient class

通过使用 REST API 提供对 MS Exchange Server（Office365）的访问。

```csharp
public abstract class ActivityClient : IActivityClient
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [MultipleServicesTokenProvider](../../aspose.email.clients.activity/activityclient/multipleservicestokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |
| virtual [Proxy](../../aspose.email.clients.activity/activityclient/proxy/) { get; set; } | 获取或设置用于代理访问 Exchange 服务器的数据。 |
| virtual [ResourceId](../../aspose.email.clients.activity/activityclient/resourceid/) { get; set; } | 获取或设置资源 ID。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
| virtual [TenantId](../../aspose.email.clients.activity/activityclient/tenantid/) { get; set; } | 获取或设置租户标识符 |
| virtual [Timeout](../../aspose.email.clients.activity/activityclient/timeout/) { get; set; } | 获取或设置操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| virtual [TokenProvider](../../aspose.email.clients.activity/activityclient/tokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.activity/activityclient/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [FetchContent](../../aspose.email.clients.activity/activityclient/fetchcontent/)(string) |  |
| [ListContent](../../aspose.email.clients.activity/activityclient/listcontent/#listcontent)(string) |  |
| [ListContent](../../aspose.email.clients.activity/activityclient/listcontent/#listcontent_1)(string, DateTime?, DateTime?) |  |
| [ListFriendlyNames](../../aspose.email.clients.activity/activityclient/listfriendlynames/)() |  |
| [ListSubscriptions](../../aspose.email.clients.activity/activityclient/listsubscriptions/)() |  |
| [StartSubscription](../../aspose.email.clients.activity/activityclient/startsubscription/)(string, Webhook) |  |
| [StopSubscription](../../aspose.email.clients.activity/activityclient/stopsubscription/)(string) |  |
| static [GetClient](../../aspose.email.clients.activity/activityclient/getclient/#getclient)(IMultipleServicesTokenProvider, string) | 初始化基于 `ActivityClient` 的类的新实例 |
| static [GetClient](../../aspose.email.clients.activity/activityclient/getclient/#getclient_1)(ITokenProvider, string) | 初始化基于 `ActivityClient` 的类的新实例 |

### 另请参见

* interface [IActivityClient](../iactivityclient/)
* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


