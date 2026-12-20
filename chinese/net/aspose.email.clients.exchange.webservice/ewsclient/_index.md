---
title: "类 EWSClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.WebService.EWSClient 类。通过使用 Exchange Web Services（EWS）提供对 MS Exchange Server 的访问。"
type: docs
weight: 2280
url: /zh/net/aspose.email.clients.exchange.webservice/ewsclient/
---
## EWSClient class

通过使用 Exchange Web Services (EWS) 提供对 MS Exchange Server 的访问。

```csharp
public abstract class EWSClient : ExchangeClientBase
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [Credentials](../../aspose.email.clients.exchange/exchangeclientbase/credentials/) { get; set; } | 获取或设置凭据 |
| [LogFileName](../../aspose.email.clients.exchange/exchangeclientbase/logfilename/) { get; set; } | 获取或设置日志文件名。 |
| virtual [MailboxUri](../../aspose.email.clients.exchange/exchangeclientbase/mailboxuri/) { get; set; } | 获取或设置邮箱 URI |
| virtual [Proxy](../../aspose.email.clients.exchange/exchangeclientbase/proxy/) { get; set; } | 获取或设置代理。 |
| virtual [Timeout](../../aspose.email.clients.exchange/exchangeclientbase/timeout/) { get; set; } | 获取或设置操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| [UseDateInLogFileName](../../aspose.email.clients.exchange/exchangeclientbase/usedateinlogfilename/) { get; set; } | 获取或设置指示是否在日志文件名中使用日期的值。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email.clients.exchange/exchangeclientbase/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_3)(string, ICredentials) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_4)(string, ICredentials, WebProxy) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_6)(string, string, string) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_2)(ExchangeVersion, string, ICredentials, WebProxy) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_5)(string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_8)(string, string, string, string) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_7)(string, string, string, WebProxy) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_9)(string, string, string, string, WebProxy) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient)(ExchangeVersion, bool, string, string, ICredentials, WebProxy) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEWSClient](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclient/#getewsclient_1)(ExchangeVersion, bool, string, string, ICredentials, WebProxy, Dictionary&lt;string, string&gt;) | 初始化基于 `EWSClient` 的类的新实例。 |
| static [GetEwsClientAsync](../../aspose.email.clients.exchange.webservice/ewsclient/getewsclientasync/)(string, ICredentials, WebProxy, CancellationToken, Dictionary&lt;string, string&gt;) | 初始化基于 `EWSClient` 的类的新实例。 |

### 另请参见

* class [ExchangeClientBase](../../aspose.email.clients.exchange/exchangeclientbase/)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../aspose.email.clients.exchange.webservice/)
* assembly [Aspose.Email](../../)


