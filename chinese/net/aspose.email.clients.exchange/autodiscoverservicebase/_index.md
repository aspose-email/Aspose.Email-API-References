---
title: "AutodiscoverServiceBase 类"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.AutodiscoverServiceBase 类。表示对 Autodiscover 服务的抽象绑定"
type: docs
weight: 1700
url: /zh/net/aspose.email.clients.exchange/autodiscoverservicebase/
---
## AutodiscoverServiceBase class

表示对 Autodiscover 服务的抽象绑定。

```csharp
public abstract class AutodiscoverServiceBase
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [AcceptGzipEncoding](../../aspose.email.clients.exchange/autodiscoverservicebase/acceptgzipencoding/) { get; set; } | 获取或设置一个值，指示是否应接受 GZip 压缩编码。 |
| [ClientRequestId](../../aspose.email.clients.exchange/autodiscoverservicebase/clientrequestid/) { get; set; } | 获取或设置请求的请求 ID。 |
| [ConnectionGroupName](../../aspose.email.clients.exchange/autodiscoverservicebase/connectiongroupname/) { get; set; } | 获取或设置请求的连接组名称。 |
| [CookieContainer](../../aspose.email.clients.exchange/autodiscoverservicebase/cookiecontainer/) { get; set; } | 获取或设置 Cookie 容器。 |
| [Credentials](../../aspose.email.clients.exchange/autodiscoverservicebase/credentials/) { get; set; } | 获取或设置用于对 Exchange Web Services 进行身份验证的凭据。设置 Credentials 属性会自动将 UseDefaultCredentials 设置为 false。 |
| [HttpHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/httpheaders/) { get; } | 获取将在每个对 EWS 的请求中发送的 HTTP 标头集合。 |
| [HttpResponseHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/httpresponseheaders/) { get; } | 获取上一次响应中的 HTTP 标头集合。 |
| [KeepAlive](../../aspose.email.clients.exchange/autodiscoverservicebase/keepalive/) { get; set; } | 获取或设置对互联网资源的请求是否应包含值为 Keep-alive 的 Connection HTTP 标头 |
| [LogFileName](../../aspose.email.clients.exchange/autodiscoverservicebase/logfilename/) { get; set; } | 获取或设置日志文件名。 |
| [PreAuthenticate](../../aspose.email.clients.exchange/autodiscoverservicebase/preauthenticate/) { get; set; } | 获取或设置一个值，指示是否应执行 HTTP 预身份验证。 |
| [RequestedServerVersion](../../aspose.email.clients.exchange/autodiscoverservicebase/requestedserverversion/) { get; } | 获取请求的服务器版本。 |
| [ReturnClientRequestId](../../aspose.email.clients.exchange/autodiscoverservicebase/returnclientrequestid/) { get; set; } | 获取或设置标志，以指示客户端是否需要服务器返回请求 ID。 |
| [SendClientLatencies](../../aspose.email.clients.exchange/autodiscoverservicebase/sendclientlatencies/) { get; set; } | 获取或设置一个值，指示客户端延迟信息是否推送到服务器。 |
| [ServerInfo](../../aspose.email.clients.exchange/autodiscoverservicebase/serverinfo/) { get; } | 获取与处理上一次请求的服务器关联的信息。如果未处理任何请求，则为 null。 |
| [Timeout](../../aspose.email.clients.exchange/autodiscoverservicebase/timeout/) { get; set; } | 获取或设置发送 HTTP 请求和接收 HTTP 响应时使用的超时时间（毫秒）。默认值为 100000。 |
| [UseDateInLogFileName](../../aspose.email.clients.exchange/autodiscoverservicebase/usedateinlogfilename/) { get; set; } | 获取或设置指示是否在日志文件名中使用日期的值。 |
| [UseDefaultCredentials](../../aspose.email.clients.exchange/autodiscoverservicebase/usedefaultcredentials/) { get; set; } | 获取或设置一个值，指示是否应使用当前登录 Windows 的用户凭据对 Exchange Web Services 进行身份验证。将 UseDefaultCredentials 设置为 true 会自动将 Credentials 属性设为 null。 |
| [UserAgent](../../aspose.email.clients.exchange/autodiscoverservicebase/useragent/) { get; set; } | 获取或设置用户代理。 |
| [WebProxy](../../aspose.email.clients.exchange/autodiscoverservicebase/webproxy/) { get; set; } | 获取或设置发送请求到 EWS 时应使用的 Web 代理。将此属性设为 null 可使用默认的 Web 代理。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [OnSerializeCustomSoapHeaders](../../aspose.email.clients.exchange/autodiscoverservicebase/onserializecustomsoapheaders/) | 提供一个事件，应用程序可以实现该事件以在发送到 Exchange 的请求中发出自定义 SOAP 标头。 |

### 另请参见

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


