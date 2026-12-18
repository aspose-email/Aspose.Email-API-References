---
title: "Aspose::Email::Clients::EmailClient 类"
linktitle: "EmailClient"
articleTitle: "EmailClient"
second_title: "Aspose.Email for C++"
description: "表示使用主机凭据创建服务器连接的客户端。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients/emailclient/
---

## EmailClient class

表示使用主机凭据创建服务器连接的客户端。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmailClient (9 overloads)](./emailclient/) | 初始化 EmailClient 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CancelAsyncOperation](./cancelasyncoperation/) | 取消异步操作。此方法仅用于 APM 操作，也称为 Begin/End 方法。请不要在 TAP 操作中使用此方法！ |
| [ConnectionFinalize](./connectionfinalize/) | 执行指定连接的完成操作 |
| [CreateConnection (2 overloads)](./createconnection/) | 为未关联线程的操作（非默认连接）创建新的独立连接。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档了解更多信息。 |
| [Dispose (2 overloads)](./dispose/) | 完成与服务器的所有操作。 |
| [EndGroupOperation](./endgroupoperation/) | 等待挂起的异步操作完成。 |
| [get_AccessToken](./get_accesstoken/) | 获取访问令牌。 |
| [get_ClientCertificates](./get_clientcertificates/) | 包含客户端证书的集合 |
| [get_ConnectionAsgmtMode](./get_connectionasgmtmode/) | 获取在多线程环境中定义连接分配模式的值 |
| [get_ConnectionCheckupPeriod](./get_connectioncheckupperiod/) | 连接检查周期（毫秒）。默认值为 5 分钟。 |
| [get_ConnectionPool](./get_connectionpool/) | 获取客户端的连接池 |
| [get_ConnectionsQuantity](./get_connectionsquantity/) | 获取多连接模式下的连接数量 |
| [get_ConnectionState](./get_connectionstate/) | 获取连接的当前状态。 |
| [get_Credentials](./get_credentials/) |  |
| [get_CurrentConnection](./get_currentconnection/) | 根据 ConnectionAsgmtMode 选项获取当前连接 |
| [get_DefaultEncoding](./get_defaultencoding/) | 获取电子邮件客户端的默认编码 |
| [get_DefaultPort](./get_defaultport/) | 获取客户端的默认端口 |
| [get_EnableLogger](./get_enablelogger/) | 获取允许启用/禁用日志记录器的值 |
| [get_GreetingTimeout](./get_greetingtimeout/) | 获取在建立连接时使用的问候超时。请注意，问候超时不能为无限。 |
| [get_Host](./get_host/) | 获取主机名。 |
| [get_LogFileName](./get_logfilename/) | 获取日志文件名 |
| [get_Logger](./get_logger/) |  |
| [get_Password](./get_password/) | 获取密码。密码限制由服务器实现定义，客户端所连接的服务器决定。 |
| [get_Port](./get_port/) | 获取端口。 |
| [get_Proxy](./get_proxy/) | 获取客户端的代理。 |
| [get_SecurityOptions](./get_securityoptions/) | 邮件客户端的安全模式。 |
| [get_SupportedEncryption](./get_supportedencryption/) | Defines the versions of SSL/TLS encryption protocols to be used. PLEASE PAY YOUR ATTENTION, you may set only those versions of protocol, which are supported by .net framework. IF SOME VERSIONS OF PROTOCOL ARE NOT SUPPORTED BY YOUR CURRENT VERSION OF .NET FRAMEWORK, THEY WILL BE IGNORED AND SKIPPED. IT MAY LEAD TO DOWNGRADE TLS SECURITY LEVEL. IN THIS CASE EXCEPTION WON'T BE GENERATED!!! Please, see EncryptionProtocols documentation for more details. Please use SetSupportedEncryptionUnsafe method if you want to set the encryption protocols without any compatibility checks. Default value is: Tls | Tls11 | Tls12 | Tls13（如果您的当前 .net 框架版本支持这些 TLS 版本） |
| [get_Timeout](./get_timeout/) | 获取邮件操作的超时时间。 |
| [get_TokenProvider](./get_tokenprovider/) | 获取 TokenProvider，以便检索访问令牌。 |
| [get_UseAuthentication](./get_useauthentication/) | 指示是否使用身份验证。 |
| [get_UseDateInLogFileName](./get_usedateinlogfilename/) | 获取指示是否在日志文件名中使用日期的值。 |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/) | 获取一个布尔值，用于控制是否在请求中发送 DefaultCredentials。此选项仅在 NTLM 身份验证时使用！ |
| [get_UseMultiConnection](./get_usemulticonnection/) | 获取指示客户端在高负载操作中是否需要使用多个连接的值。请注意，使用此模式不一定会提升性能。 |
| [get_UsePipelining](./get_usepipelining/) | 获取指示是否启用流水线模式的对象。 |
| [get_Username](./get_username/) | 获取用户名。 |
| [GetCapabilities](./getcapabilities/) |  |
| [InitializeConnectionPool](./initializeconnectionpool/) |  |
| [initializeLogger](./initializelogger/) |  |
| [Noop (3 overloads)](./noop/) | “No operation” 命令 |
| [ResetLogSettings](./resetlogsettings/) | 将日志设置重置为默认值。 |
| [set_AccessToken](./set_accesstoken/) | 设置访问令牌。 |
| [set_ConnectionAsgmtMode](./set_connectionasgmtmode/) | 设置定义多线程环境中连接分配模式的值。 |
| [set_ConnectionCheckupPeriod](./set_connectioncheckupperiod/) | 连接检查周期（毫秒）。默认值为 5 分钟。 |
| [set_ConnectionPool](./set_connectionpool/) | 为客户端设置连接池。 |
| [set_ConnectionsQuantity](./set_connectionsquantity/) | 设置多连接模式下的连接数量。 |
| [set_Credentials](./set_credentials/) |  |
| [set_DefaultEncoding](./set_defaultencoding/) | 为电子邮件客户端设置默认编码。 |
| [set_EnableLogger](./set_enablelogger/) | 设置允许启用/禁用日志记录器的值。 |
| [set_GreetingTimeout](./set_greetingtimeout/) | 设置建立连接时使用的问候超时时间。请注意，问候超时时间不能为无限。 |
| [set_Host](./set_host/) | 设置主机名。 |
| [set_LogFileName](./set_logfilename/) | 设置日志文件名。 |
| [set_Logger](./set_logger/) |  |
| [set_Password](./set_password/) | 设置密码。密码限制由服务器实现定义，客户端所连接的服务器决定。 |
| [set_Port](./set_port/) | 设置端口。 |
| [set_Proxy](./set_proxy/) | 为客户端设置代理。 |
| [set_SecurityOptions](./set_securityoptions/) | 邮件客户端的安全模式。 |
| [set_SupportedEncryption](./set_supportedencryption/) | Defines the versions of SSL/TLS encryption protocols to be used. PLEASE PAY YOUR ATTENTION, you may set only those versions of protocol, which are supported by .net framework. IF SOME VERSIONS OF PROTOCOL ARE NOT SUPPORTED BY YOUR CURRENT VERSION OF .NET FRAMEWORK, THEY WILL BE IGNORED AND SKIPPED. IT MAY LEAD TO DOWNGRADE TLS SECURITY LEVEL. IN THIS CASE EXCEPTION WON'T BE GENERATED!!! Please, see EncryptionProtocols documentation for more details. Please use SetSupportedEncryptionUnsafe method if you want to set the encryption protocols without any compatibility checks. Default value is: Tls | Tls11 | Tls12 | Tls13（如果您的当前 .net 框架版本支持这些 TLS 版本） |
| [set_Timeout](./set_timeout/) | 设置邮件操作的超时时间。 |
| [set_TokenProvider](./set_tokenprovider/) | 设置 TokenProvider，以便检索访问令牌。 |
| [set_UseAuthentication](./set_useauthentication/) | 指示是否使用身份验证。 |
| [set_UseDateInLogFileName](./set_usedateinlogfilename/) | 设置指示是否在日志文件名中使用日期的值。 |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/) | 设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。此选项仅用于 NTLM 身份验证！ |
| [set_UseMultiConnection](./set_usemulticonnection/) | 设置指示客户端在高负载操作中是否需要使用多个连接的值。请注意，使用此模式不一定会提升性能。 |
| [set_UsePipelining](./set_usepipelining/) | 设置指示是否启用流水线模式的对象。 |
| [set_Username](./set_username/) | 设置用户名。 |
| [SetCredentials](./setcredentials/) |  |
| [SetSupportedEncryptionUnsafe](./setsupportedencryptionunsafe/) | 定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。请使用 SupportedEncryption 属性安全地仅设置 .net 框架明确支持的协议。请注意，如果您当前的 .net 框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。 |
| [ValidateCredentials](./validatecredentials/) | 检查凭据是否有效 |
| [Aspose::Email::Clients::Imap::ImapClient](./asposeemailclientsimapimapclient/) |  |
| [Aspose::Email::Clients::Pop3::Pop3Client](./asposeemailclientspop3pop3client/) |  |
| [Aspose::Email::Clients::Smtp::SmtpClient](./asposeemailclientssmtpsmtpclient/) |  |
| [accessToken](./accesstoken/) |  |
| [clientType](./clienttype/) |  |
| [connectionPool](./connectionpool/) |  |
| [logger](./logger/) |  |
| [loggerSyncObj](./loggersyncobj/) |  |
| [logManagerSyncObj](./logmanagersyncobj/) |  |
| [password](./password/) |  |
| [tokenProvider](./tokenprovider/) |  |
| [username](./username/) |  |

