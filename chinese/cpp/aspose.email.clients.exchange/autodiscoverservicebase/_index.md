---
title: "Aspose::Email::Clients::Exchange::AutodiscoverServiceBase 类"
linktitle: "AutodiscoverServiceBase"
articleTitle: "AutodiscoverServiceBase"
second_title: "Aspose.Email for C++"
description: "表示 对 Autodiscover 服务 的 抽象 绑定。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange/autodiscoverservicebase/
---

## AutodiscoverServiceBase class

表示 对 Autodiscover 服务 的 抽象 绑定。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AutodiscoverServiceBase (2 overloads)](./autodiscoverservicebase/) | 初始化 AutodiscoverServiceBase 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CustomXmlSerializationDelegate](./customxmlserializationdelegate/) | 定义一个委托，用于在向 Exchange 发送 SOAP 请求时允许应用程序发出自定义 XML。 |
| [DoOnSerializeCustomSoapHeaders](./doonserializecustomsoapheaders/) | 调用自定义 SOAP 标头序列化事件处理程序（如果已定义）。 |
| [get_AcceptGzipEncoding](./get_acceptgzipencoding/) | 获取一个值，指示是否应接受 GZip 压缩编码。 |
| [get_ClientRequestId](./get_clientrequestid/) | 获取请求的 ID。 |
| [get_ConnectionGroupName](./get_connectiongroupname/) | 获取请求的连接组名称。 |
| [get_CookieContainer](./get_cookiecontainer/) | 获取 Cookie 容器。 |
| [get_Credentials](./get_credentials/) | 获取用于对 Exchange Web Services 进行身份验证的凭据。设置 Credentials 属性会自动将 UseDefaultCredentials 设置为 false。 |
| [get_HttpHeaders](./get_httpheaders/) | 获取将随每个对 EWS 的请求一起发送的 HTTP 标头集合。 |
| [get_HttpResponseHeaders](./get_httpresponseheaders/) | 获取上一次响应中的 HTTP 标头集合。 |
| [get_KeepAlive](./get_keepalive/) | 获取对互联网资源的请求是否应包含值为 Keep-alive 的 Connection HTTP 标头。 |
| [get_LogFileName](./get_logfilename/) | 获取日志文件名 |
| [get_Logger](./get_logger/) | 诊断日志记录器 |
| [get_PreAuthenticate](./get_preauthenticate/) | 获取一个值，指示是否应执行 HTTP 预身份验证。 |
| [get_RequestedServerVersion](./get_requestedserverversion/) | 获取请求的服务器版本。 |
| [get_ReturnClientRequestId](./get_returnclientrequestid/) | 获取指示客户端是否需要服务器返回请求 ID 的标志。 |
| [get_SendClientLatencies](./get_sendclientlatencies/) | 获取一个值，指示客户端延迟信息是否推送到服务器。 |
| [get_ServerInfo](./get_serverinfo/) | 获取与处理上一次请求的服务器关联的信息。如果没有处理任何请求，则为 null。 |
| [get_SessionKey](./get_sessionkey/) | 获取会话密钥。 |
| [get_SuppressXmlVersionHeader](./get_suppressxmlversionheader/) | 用于测试：抑制生成 SOAP 版本标头。 |
| [get_Timeout](./get_timeout/) | 获取发送 HTTP 请求和接收 HTTP 响应时使用的超时时间（毫秒）。默认值为 100000。 |
| [get_TimeZone](./get_timezone/) | 获取此服务所作用的时区。 |
| [get_UseDateInLogFileName](./get_usedateinlogfilename/) | 获取指示是否在日志文件名中使用日期的值。 |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/) | 获取一个值，指示是否应使用当前登录 Windows 的用户凭据来对 Exchange Web Services 进行身份验证。将 UseDefaultCredentials 设置为 true 会自动将 Credentials 属性设为 null。 |
| [get_UserAgent](./get_useragent/) | 获取用户代理。 |
| [get_WebProxy](./get_webproxy/) | 获取在向 EWS 发送请求时应使用的 Web 代理。将此属性设置为 null 以使用默认的 Web 代理。 |
| [initializeLogger](./initializelogger/) |  |
| [InternalProcessHttpErrorResponse](./internalprocesshttperrorresponse/) | 处理 HTTP 错误响应 |
| [Log (5 overloads)](./log/) |  |
| [PrepareHttpWebRequestForUrl](./preparehttpwebrequestforurl/) | 创建 HttpWebRequest 实例并根据此服务对象的配置使用适当的参数进行初始化。 |
| [SaveHttpResponseHeaders](./savehttpresponseheaders/) | 保存 HTTP 响应标头。 |
| [set_AcceptGzipEncoding](./set_acceptgzipencoding/) | 设置一个值，指示是否应接受 GZip 压缩编码。 |
| [set_ClientRequestId](./set_clientrequestid/) | 设置请求的请求 ID。 |
| [set_ConnectionGroupName](./set_connectiongroupname/) | 设置请求的连接组名称。 |
| [set_CookieContainer](./set_cookiecontainer/) | 设置 Cookie 容器。 |
| [set_Credentials](./set_credentials/) | 设置用于与 Exchange Web Services 进行身份验证的凭据。设置 Credentials 属性会自动将 UseDefaultCredentials 设置为 false。 |
| [set_KeepAlive](./set_keepalive/) | 设置是否在对互联网资源的请求中包含值为 Keep-alive 的 Connection HTTP 标头 |
| [set_LogFileName](./set_logfilename/) | 设置日志文件名。 |
| [set_PreAuthenticate](./set_preauthenticate/) | 设置一个值，指示是否应执行 HTTP 预身份验证。 |
| [set_ReturnClientRequestId](./set_returnclientrequestid/) | 设置标志以指示客户端是否需要服务器返回请求 ID。 |
| [set_SendClientLatencies](./set_sendclientlatencies/) | 设置一个值，指示客户端延迟信息是否推送到服务器。 |
| [set_ServerInfo](./set_serverinfo/) | 获取与处理上一次请求的服务器关联的信息。如果没有处理任何请求，则为 null。 |
| [set_SuppressXmlVersionHeader](./set_suppressxmlversionheader/) | 用于测试：抑制生成 SOAP 版本标头。 |
| [set_Timeout](./set_timeout/) | 设置发送 HTTP 请求和接收 HTTP 响应时使用的超时时间（毫秒）。默认值为 100000。 |
| [set_UseDateInLogFileName](./set_usedateinlogfilename/) | 设置指示是否在日志文件名中使用日期的值。 |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/) | 设置一个值，指示是否应使用当前登录 Windows 的用户凭据来对 Exchange Web Services 进行身份验证。将 UseDefaultCredentials 设置为 true 会自动将 Credentials 属性设为 null。 |
| [set_UserAgent](./set_useragent/) | 设置用户代理。 |
| [set_WebProxy](./set_webproxy/) | 设置在向 EWS 发送请求时应使用的 Web 代理。将此属性设置为 null 以使用默认的 Web 代理。 |
| [AutodiscoverRequest](./autodiscoverrequest/) |  |
| [AutodiscoverService](./autodiscoverservice/) |  |
| [AccountIsLocked](./accountislocked/) | 指示账户被锁定的特殊 HTTP 状态码。 |
| [OnSerializeCustomSoapHeaders](./onserializecustomsoapheaders/) | 提供一个事件，应用程序可以实现该事件以在发送到 Exchange 的请求中发出自定义 SOAP 标头。 |

