---
title: "Aspose.Email.Clients"
second_title: "Aspose.Email 的 .NET API 参考"
description: "所有邮件客户端共享的类型，例如凭证、OAuth 令牌、代理和连接设置"
type: docs
weight: 70
url: /zh/net/aspose.email.clients/
---
所有邮件客户端共享的类型，例如凭据、OAuth 令牌、代理和连接设置。

## 类

| 类 | 描述 |
| --- | --- |
| [AsyncCommandResultEventArgs](./asynccommandresulteventargs/) | [`AsyncCommandResultEventArgs`](../aspose.email.clients/asynccommandresulteventargs/) 包含事件数据。 |
| [BindIPEndPointHandler](./bindipendpointhandler/) | 如果需要使用特定的本地端点，请使用 BindIPEndPointHandler。 |
| [CommandStatus](./commandstatus/) | 指示操作的结果。 |
| [EmailClient](./emailclient/) | 表示使用主机凭证创建服务器连接的客户端。 |
| [HttpProxy](./httpproxy/) | HTTP 代理客户端。 |
| [MessageInfoBase](./messageinfobase/) | MessageInfo 表示从邮件服务器获取的电子邮件信息。 |
| [NameValuePair](./namevaluepair/) | 扩展属性。 |
| [NetworkException](./networkexception/) | 当网络连接失败时抛出。 |
| [OAuthNetworkCredential](./oauthnetworkcredential/) | 表示用于 OAuth 身份验证的 NetworkCredential。 |
| [OAuthToken](./oauthtoken/) | 包含 OAuth 令牌数据，例如令牌值、令牌类型、过期日期。 |
| [PageInfo](./pageinfo/) | 在使用分页方法时，包含检索页面的信息。 |
| [PipeliningStatus](./pipeliningstatus/) | 定义邮件客户端的流水线状态。 |
| [Proxy](./proxy/) | 基础代理客户端。 |
| [SocksProxy](./socksproxy/) | SOCKS 代理客户端。支持的协议版本为 SOCKS4 和 SOCKS5。 |
| [TokenProvider](./tokenprovider/) | 类 TokenProvider 允许检索邮件服务的访问令牌。 |
## 接口

| 接口 | 描述 |
| --- | --- |
| [IAsyncResultExt](./iasyncresultext/) | 表示异步操作的扩展状态。 |
| [IAsyncTokenProvider](./iasynctokenprovider/) | 定义允许异步检索访问令牌的接口。 |
| [ICommand](./icommand/) | 定义一个命令。 |
| [IConnection](./iconnection/) | IConnectionAdapter 允许管理到服务器的连接。 |
| [IMultipleServicesTokenProvider](./imultipleservicestokenprovider/) | 定义允许检索访问令牌的接口。 |
| [ITokenProvider](./itokenprovider/) | 定义允许检索访问令牌的接口。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [AsyncCommandResults](./asynccommandresults/) | 异步命令的结果。 |
| [CompressionType](./compressiontype/) | 邮件协议使用的压缩类型 |
| [ConnectionAsgmtType](./connectionasgmttype/) | 定义多线程环境中连接分配的算法 |
| [ConnectionState](./connectionstate/) | 描述连接的当前状态。 |
| [HttpAuthenticationMethods](./httpauthenticationmethods/) | HTTP 代理支持的身份验证方法 |
| [MultiConnectionMode](./multiconnectionmode/) | 枚举模式，指示客户端在高负载操作中如何使用多个连接。 |
| [PipeliningMode](./pipeliningmode/) | 定义邮件客户端如何支持流水线。 |
| [SecurityOptions](./securityoptions/) | 邮件客户端的安全模式 |
| [SocksAuthenticationMethods](./socksauthenticationmethods/) | SOCKS 协议支持的身份验证方法 |
| [SocksVersion](./socksversion/) | SOCKS 协议的版本 |
| [TokenType](./tokentype/) | 定义 OAuth 令牌类型 |


