---
title: "Aspose::Email::Clients::Exchange::AutodiscoverService 类"
linktitle: "AutodiscoverService"
articleTitle: "AutodiscoverService"
second_title: "Aspose.Email for C++"
description: "表示 与 Exchange Autodiscover 服务 的 绑定。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange/autodiscoverservice/
---

## AutodiscoverService class

**Inherits:** Aspose::Email::Clients::Exchange::AutodiscoverServiceBase

表示 与 Exchange Autodiscover 服务 的 绑定。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AutodiscoverService (8 overloads)](./autodiscoverservice/) | 初始化 AutodiscoverService 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Func](./func/) |  |
| [FuncC](./funcc/) |  |
| [Assert](./assert/) |  |
| [CreateExceptionResponse](./createexceptionresponse/) |  |
| [get_DnsServerAddress](./get_dnsserveraddress/) | 获取 DNS 服务器地址。 |
| [get_Domain](./get_domain/) | 获取此服务绑定的域。当设置此属性时，域名将用于自动确定 Autodiscover 服务的 URL。 |
| [get_EnableScpLookup](./get_enablescplookup/) | 获取一个值，指示在确定 Autodiscover 服务 URL 时，AutodiscoverService 是否应执行 SCP（ServiceConnectionPoint）记录查找。 |
| [get_GetScpUrlsForDomainCallback](./get_getscpurlsfordomaincallback/) | 获取用于解析指定域的 Autodiscover SCP URL 的委托。 |
| [get_IsExternal](./get_isexternal/) | 获取一个值，指示 URL 所指向的 Autodiscover 服务是内部（企业网络内部）还是外部（企业网络外部）。 |
| [get_RedirectionUrlValidationCallback](./get_redirectionurlvalidationcallback/) | 获取重定向 URL 验证回调。 |
| [get_Url](./get_url/) | 获取此服务绑定的 URL。 |
| [GetAutodiscoverServiceHosts](./getautodiscoverservicehosts/) | 获取 autodiscover 服务主机列表。 |
| [GetAutodiscoverServiceUrls](./getautodiscoverserviceurls/) | 获取 autodiscover 服务 URL 列表。 |
| [GetDomainSettings (3 overloads)](./getdomainsettings/) | 检索一组域的指定设置。 |
| [GetLegacyUserSettings](./getlegacyusersettings/) | 调用旧版 Autodiscover 服务以检索配置设置。 |
| [GetRedirectionUrlFromDnsSrvRecord](./getredirectionurlfromdnssrvrecord/) | 获取 DNS 中的 autodiscover SRV 记录并构建 autodiscover URL。 |
| [GetUserSettings (2 overloads)](./getusersettings/) | 使用 Autodiscover SOAP 服务获取用户设置。 |
| [GetUsersSettings](./getuserssettings/) | 检索一组用户的指定设置。 |
| [InternalGetLegacyUserSettings](./internalgetlegacyusersettings/) | 从 Autodiscover 旧版端点获取用户设置。 |
| [InternalGetSoapUserSettings](./internalgetsoapusersettings/) | 调用 SOAP Autodiscover 服务以获取单个 SMTP 地址的用户设置。 |
| [PrepareHttpWebRequestForUrl](./preparehttpwebrequestforurl/) | 创建 HttpWebRequest 实例并根据此服务对象的配置使用适当的参数进行初始化。 |
| [ProcessHttpErrorResponse](./processhttperrorresponse/) | 处理 HTTP 错误响应。 |
| [set_DnsServerAddress](./set_dnsserveraddress/) | 设置 DNS 服务器地址。 |
| [set_Domain](./set_domain/) | 设置此服务绑定的域。当设置此属性时，域名将用于自动确定 Autodiscover 服务的 URL。 |
| [set_EnableScpLookup](./set_enablescplookup/) | 设置一个值，指示在确定 Autodiscover 服务 URL 时，AutodiscoverService 是否应执行 SCP（ServiceConnectionPoint）记录查找。 |
| [set_GetScpUrlsForDomainCallback](./set_getscpurlsfordomaincallback/) | 设置用于解析指定域的 Autodiscover SCP URL 的委托。 |
| [set_IsExternal](./set_isexternal/) | 获取一个值，指示 URL 所指向的 Autodiscover 服务是内部（企业网络内部）还是外部（企业网络外部）。 |
| [set_RedirectionUrlValidationCallback](./set_redirectionurlvalidationcallback/) | 设置重定向 URL 验证回调。 |
| [set_Url](./set_url/) | 设置此服务绑定的 URL。 |
| [TraceResponse](./traceresponse/) | 跟踪响应。 |
| [ValidateParam](./validateparam/) |  |
| [AutodiscoverMaxRedirections](./autodiscovermaxredirections/) | Autodiscover 调用将遵循的 Url（或地址）重定向的最大次数 |

