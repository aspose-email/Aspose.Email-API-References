---
title: "接口 IActivityClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.IActivityClient 接口。表示 Exchange REST 客户端的接口。"
type: docs
weight: 1160
url: /zh/net/aspose.email.clients.activity/iactivityclient/
---
## IActivityClient interface

表示 Exchange REST 客户端的接口。

```csharp
public interface IActivityClient : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [MultipleServicesTokenProvider](../../aspose.email.clients.activity/iactivityclient/multipleservicestokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |
| [Proxy](../../aspose.email.clients.activity/iactivityclient/proxy/) { get; set; } | 获取或设置用于代理访问 Exchange 服务器的数据。 |
| [ResourceId](../../aspose.email.clients.activity/iactivityclient/resourceid/) { get; set; } | 获取或设置资源 ID。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
| [TenantId](../../aspose.email.clients.activity/iactivityclient/tenantid/) { get; set; } | 获取或设置租户标识符 |
| [Timeout](../../aspose.email.clients.activity/iactivityclient/timeout/) { get; set; } | 获取或设置操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| [TokenProvider](../../aspose.email.clients.activity/iactivityclient/tokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [FetchContent](../../aspose.email.clients.activity/iactivityclient/fetchcontent/)(string) | 此操作获取指定内容 ID 当前可检索的内容。 |
| [ListContent](../../aspose.email.clients.activity/iactivityclient/listcontent/#listcontent)(string) | 此操作列出指定内容类型当前可检索的内容。该内容是从多个数据中心的多个服务器收集的操作和事件的聚合。内容将按照聚合可用的顺序列出，但聚合内的事件和操作不保证是顺序的。默认情况下，如果省略 startTime 和 endTime，则返回最近 24 小时内可用的内容。 |
| [ListContent](../../aspose.email.clients.activity/iactivityclient/listcontent/#listcontent_1)(string, DateTime?, DateTime?) | 此操作列出指定内容类型当前可检索的内容。该内容是从多个数据中心的多个服务器收集的操作和事件的聚合。内容将按照聚合可用的顺序列出，但聚合内的事件和操作不保证是顺序的。 |
| [ListFriendlyNames](../../aspose.email.clients.activity/iactivityclient/listfriendlynames/)() | 此操作检索由 GUID 标识的数据源中对象的友好名称。 |
| [ListSubscriptions](../../aspose.email.clients.activity/iactivityclient/listsubscriptions/)() | 此操作返回当前订阅的集合以及相关的 webhook。 |
| [StartSubscription](../../aspose.email.clients.activity/iactivityclient/startsubscription/)(string, Webhook) | 启动对指定内容类型的订阅。如果已存在对该内容类型的订阅，则此操作用于：- 更新活动 webhook 的属性 - 启用因失败通知过多而被禁用的 webhook - 通过指定更晚的或 null 的过期日期重新启用已过期的 webhook - 移除 webhook |
| [StopSubscription](../../aspose.email.clients.activity/iactivityclient/stopsubscription/)(string) | 此操作停止对指定内容类型的订阅。订阅停止后，您将不再收到通知，也无法检索可用内容。如果稍后重新启动订阅，您将从那时起访问新内容。您将无法检索在订阅停止到重新启动期间可用的内容。 |

### 另请参见

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


