---
title: "Aspose::Email::Clients 命名空间"
linktitle: "Aspose::Email::Clients"
articleTitle: "Aspose::Email::Clients"
second_title: "Aspose.Email for C++"
description: "Aspose::Email::Clients 命名空间提供用于发送、接收和管理电子邮件通信的核心客户端抽象和实用工具。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients/
---

## Aspose::Email::Clients namespace

它定义了诸如 IConnection 和 ICommand 之类的接口、具体客户端类、代理支持以及异步操作类型，使开发人员能够在各种协议中集成电子邮件功能。使用这些类型构建具有可定制网络和错误处理的强大电子邮件客户端应用程序。


## 类

| 名称 | 描述 |
| --- | --- |
| [AsyncCommandResultEventArgs](./asynccommandresulteventargs/) | AsyncCommandResultEventArgs 包含事件数据。 |
| [CommandStatus](./commandstatus/) | 指示操作的结果。 |
| [Details_NetworkException](./details_networkexception/) | 如果出现网络连接失败，则抛出异常。 |
| [EmailClient](./emailclient/) | 表示使用主机凭据创建服务器连接的客户端。 |
| [HttpProxy](./httpproxy/) | HTTP 代理客户端。 |
| [IAsyncResultExt](./iasyncresultext/) | 表示异步操作的扩展状态。 |
| [ICommand](./icommand/) | 定义一个命令。 |
| [IConnection](./iconnection/) | IConnectionAdapter 允许管理到服务器的连接。 |
| [IMultipleServicesTokenProvider](./imultipleservicestokenprovider/) | 定义允许检索访问令牌的接口。 |
| [ITokenProvider](./itokenprovider/) | 定义允许检索访问令牌的接口。 |
| [MessageInfoBase](./messageinfobase/) | MessageInfo 表示从邮件服务器获取的电子邮件信息。 |
| [NameValuePair](./namevaluepair/) | 扩展属性。 |
| [OAuthNetworkCredential](./oauthnetworkcredential/) | 表示用于 OAuth 身份验证的 NetworkCredential。 |
| [OAuthToken](./oauthtoken/) | 包含 OAuth 令牌数据，如令牌值、令牌类型、过期日期。 |
| [PageInfo](./pageinfo/) | 包含在使用分页方法时检索的页面信息。 |
| [PipeliningStatus](./pipeliningstatus/) | 定义邮件客户端的流水线状态。 |
| [Proxy](./proxy/) | 基础代理客户端。 |
| [SecurityOptionsExtensions](./securityoptionsextensions/) |  |
| [SocksProxy](./socksproxy/) | SOCKS 代理客户端。支持的协议版本为 SOCKS4 和 SOCKS5。 |
| [TokenProvider](./tokenprovider/) | 类 TokenProvider 允许检索邮件服务的访问令牌。 |

## 枚举

| 名称 | 描述 |
| --- | --- |
| [AsyncCommandResults](./asynccommandresults/) | 异步命令的结果。 |
| [CompressionType](./compressiontype/) | 邮件协议使用的压缩类型。 |
| [ConnectionAsgmtType](./connectionasgmttype/) | 定义多线程环境中连接分配的算法。 |
| [ConnectionState](./connectionstate/) | 描述连接的当前状态。 |
| [HttpAuthenticationMethods](./httpauthenticationmethods/) | HTTP 代理支持的身份验证方法。 |
| [MultiConnectionMode](./multiconnectionmode/) | 枚举模式，指示客户端必须如何使用多个连接。 |
| [PipeliningMode](./pipeliningmode/) | 定义邮件客户端如何支持流水线。 |
| [SecurityOptions](./securityoptions/) | 邮件客户端的安全模式。 |
| [SocksAuthenticationMethods](./socksauthenticationmethods/) | SOCKS 协议支持的身份验证方法。 |
| [SocksVersion](./socksversion/) | SOCKS 协议的版本。 |
| [TokenType](./tokentype/) | 定义 OAuth 令牌类型 |

