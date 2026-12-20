---
title: "类 GmailClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.GmailClient 类。 Gmail 客户端的基类"
type: docs
weight: 14390
url: /zh/net/aspose.email.clients.google/gmailclient/
---
## GmailClient class

Gmail 客户端的基类

```csharp
public abstract class GmailClient : IBaseGmailClient
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AccessToken](../../aspose.email.clients.google/gmailclient/accesstoken/) { get; set; } | 获取或设置 OAuth 2.0 访问令牌。如果设置了刷新令牌，访问令牌将自动生成。 |
| virtual [DefaultEmail](../../aspose.email.clients.google/gmailclient/defaultemail/) { get; } | 获取或设置默认电子邮件地址 |
| virtual [Proxy](../../aspose.email.clients.google/gmailclient/proxy/) { get; set; } | 获取或设置代理。 |
| virtual [Timeout](../../aspose.email.clients.google/gmailclient/timeout/) { get; set; } | 获取或设置操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| static [DefaultTimeout](../../aspose.email.clients.google/gmailclient/defaulttimeout/) { get; set; } | 获取或设置 ActiveSync 客户端实例的默认超时时间值。默认值为 100,000 毫秒（100 秒）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.google/gmailclient/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| virtual [RefreshToken](../../aspose.email.clients.google/gmailclient/refreshtoken/)() | 刷新访问令牌。 |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance_1)(string, string) | 获取 Gmail 客户端实例 |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance)(string, IWebProxy, string) | 获取 Gmail 客户端实例 |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance_3)(string, string, string, string) | 获取 Gmail 客户端实例 |
| static [GetInstance](../../aspose.email.clients.google/gmailclient/getinstance/#getinstance_2)(string, string, string, IWebProxy, string) | 获取 Gmail 客户端实例 |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync_1)(string, string) | 获取 Gmail 客户端实例以进行异步操作。 |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync)(string, IWebProxy, string) | 获取 Gmail 客户端实例以进行异步操作。 |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync_3)(string, string, string, string) | 获取 Gmail 客户端实例以进行异步操作。 |
| static [GetInstanceAsync](../../aspose.email.clients.google/gmailclient/getinstanceasync/#getinstanceasync_2)(string, string, string, IWebProxy, string) | 获取 Gmail 客户端实例以进行异步操作。 |

### 另请参见

* interface [IBaseGmailClient](../ibasegmailclient/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


