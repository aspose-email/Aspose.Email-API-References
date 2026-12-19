---
title: "SmtpClient"
second_title: "Aspose.Email for Java API 参考"
description: "允许应用程序使用简单邮件传输协议 SMTP 发送消息。"
type: docs
weight: 674
url: /zh/java/com.aspose.email/smtpclient/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.EmailClient](../../com.aspose.email/emailclient)

**All Implemented Interfaces:**
[com.aspose.email.IMailTransferAgent](../../com.aspose.email/imailtransferagent)
```
public final class SmtpClient extends EmailClient implements IMailTransferAgent
```

允许应用程序使用简单邮件传输协议 (SMTP) 发送消息。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SmtpClient()](#SmtpClient--) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host)](#SmtpClient-java.lang.String-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, short securityOptions)](#SmtpClient-java.lang.String-short-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port)](#SmtpClient-java.lang.String-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port, int securityOptions)](#SmtpClient-java.lang.String-int-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, String username, String password)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, String username, String password, int securityOptions)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port, String username, String password)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port, String username, String password, int securityOptions)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, String username, String authInfo, boolean useOAuth)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, String username, String authInfo, boolean useOAuth, int securityOptions)](#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)](#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, String username, ITokenProvider tokenProvider)](#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, String username, ITokenProvider tokenProvider, int securityOptions)](#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port, String username, ITokenProvider tokenProvider)](#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
| [SmtpClient(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)](#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-) | 初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)](#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | 开始异步转发电子邮件。 |
| [beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)](#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | 开始异步转发电子邮件。 |
| [beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步转发电子邮件。 |
| [beginForward(IConnection connection, String sender, String recipient, MailMessage message)](#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | 开始异步转发电子邮件。 |
| [beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback)](#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | 开始异步转发电子邮件。 |
| [beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步转发电子邮件。 |
| [beginForward(String sender, MailAddressCollection recipients, MailMessage message)](#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | 开始异步转发电子邮件。 |
| [beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)](#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | 开始异步转发电子邮件。 |
| [beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步转发电子邮件。 |
| [beginForward(String sender, String recipient, MailMessage message)](#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | 开始异步转发电子邮件。 |
| [beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback)](#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | 开始异步转发电子邮件。 |
| [beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)](#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步转发电子邮件。 |
| [beginNoop()](#beginNoop--) | 开始执行 'No operation' 命令 |
| [beginNoop(IConnection connection)](#beginNoop-com.aspose.email.IConnection-) | 开始执行 'No operation' 命令 |
| [beginNoop(IConnection connection, System.AsyncCallback callback)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始执行 'No operation' 命令 |
| [beginNoop(IConnection connection, System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始执行 'No operation' 命令 |
| [beginNoop(System.AsyncCallback callback)](#beginNoop-com.aspose.ms.System.AsyncCallback-) | 开始执行 'No operation' 命令 |
| [beginNoop(System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始执行 'No operation' 命令 |
| [beginSend(IConnection connection, MailMessage message)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, MailMessage[] messages)](#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage...-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, Iterable<MailMessage> messages)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, String from, String recipients, String subject, String body)](#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback)](#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSend(MailMessage message)](#beginSend-com.aspose.email.MailMessage-) | 开始异步发送电子邮件。 |
| [beginSend(MailMessage message, System.AsyncCallback callback)](#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(MailMessage message, System.AsyncCallback callback, Object state)](#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSend(MailMessage[] messages)](#beginSend-com.aspose.email.MailMessage...-) | 开始异步发送电子邮件。 |
| [beginSend(Iterable<MailMessage> messages)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--) | 开始异步发送电子邮件。 |
| [beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--) | 开始异步发送电子邮件。 |
| [beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)](#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSend(String from, String recipients, String subject, String body)](#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 开始异步发送电子邮件。 |
| [beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback)](#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始异步发送电子邮件。 |
| [beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)](#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步发送电子邮件。 |
| [beginSendQueue()](#beginSendQueue--) | 开始执行 'No operation' 命令 |
| [beginSendQueue(System.AsyncCallback callback)](#beginSendQueue-com.aspose.ms.System.AsyncCallback-) | 开始执行 'No operation' 命令 |
| [beginSendQueue(System.AsyncCallback callback, Object state)](#beginSendQueue-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始执行 'No operation' 命令 |
| [beginValidateCredentials()](#beginValidateCredentials--) | 开始执行凭据验证 |
| [beginValidateCredentials(IConnection connection)](#beginValidateCredentials-com.aspose.email.IConnection-) | 开始执行凭据验证 |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始执行凭据验证 |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始执行凭据验证 |
| [beginValidateCredentials(System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-) | 开始执行凭据验证 |
| [beginValidateCredentials(System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始执行凭据验证 |
| [bindIPEndPoint(BindIPEndPointHandler handler)](#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | 将 Socket 与本地端点关联。 |
| [cancelAsyncOperation(System.IAsyncResult asyncResult)](#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-) | 取消异步操作。 |
| [close()](#close--) |  |
| [connectIPEndPoint(BindIPEndPointHandler handler)](#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | 将 Socket 与远程端点关联。 |
| [createConnection()](#createConnection--) | 为未绑定到线程的操作创建新的独立连接（非默认连接）。 |
| [createConnection(boolean createAsDefaultConnection)](#createConnection-boolean-) | 为操作创建新的（默认或独立）连接。 |
| [dispose()](#dispose--) | 完成与服务器的所有操作。 |
| [endBeginSendQueue(System.IAsyncResult asyncResult)](#endBeginSendQueue-com.aspose.ms.System.IAsyncResult-) | 等待挂起的异步操作完成。 |
| [endForward(System.IAsyncResult asyncResult)](#endForward-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endNoop(System.IAsyncResult asyncResult)](#endNoop-com.aspose.ms.System.IAsyncResult-) | 等待挂起的异步操作完成。 |
| [endSend(System.IAsyncResult asyncResult)](#endSend-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endValidateCredentials(System.IAsyncResult asyncResult)](#endValidateCredentials-com.aspose.ms.System.IAsyncResult-) | 等待挂起的异步操作完成。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [forward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)](#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | 将指定的消息转发给收件人 |
| [forward(IConnection connection, String sender, MailAddressCollection recipients, InputStream messageStream)](#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-) | 将指定的消息转发给收件人 |
| [forward(IConnection connection, String sender, String recipient, MailMessage message)](#forward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | 将指定的消息转发给收件人 |
| [forward(String sender, MailAddressCollection recipients, MailMessage message)](#forward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-) | 将指定的消息转发给收件人 |
| [forward(String sender, MailAddressCollection recipients, InputStream messageStream)](#forward-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-) | 将指定的消息转发给收件人 |
| [forward(String sender, String recipient, MailMessage message)](#forward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-) | 将指定的消息转发给收件人 |
| [getAccessToken()](#getAccessToken--) | 获取或设置访问令牌。 |
| [getAllowedAuthentication()](#getAllowedAuthentication--) | 获取或设置用户允许的身份验证类型枚举 |
| [getCapabilities()](#getCapabilities--) | 获取功能。 |
| [getClass()](#getClass--) |  |
| [getClientCertificates()](#getClientCertificates--) | 包含客户端证书集合 |
| [getConnectionAsgmtMode()](#getConnectionAsgmtMode--) | 获取或设置在多线程环境中定义连接分配模式的值。以下是连接类型：- 主连接是随邮件客户端一起创建和释放的连接，不能手动创建或释放。 |
| [getConnectionCheckupPeriod()](#getConnectionCheckupPeriod--) | 连接检查周期（毫秒）。 |
| [getConnectionState()](#getConnectionState--) | 获取连接的当前状态。 |
| [getConnectionsQuantity()](#getConnectionsQuantity--) | 获取或设置多连接模式下的连接数量 |
| [getCurrentConnection()](#getCurrentConnection--) | 根据 ConnectionAsgmtMode 选项获取当前连接 |
| [getDefaultPort()](#getDefaultPort--) | 获取客户端的默认端口 |
| [getDeliveryMethod()](#getDeliveryMethod--) | 获取或设置投递方式。 |
| [getEnableLogger()](#getEnableLogger--) | 获取或设置允许启用/禁用日志记录器的值 |
| [getGreetingTimeout()](#getGreetingTimeout--) | 获取或设置建立连接时使用的问候超时时间。 |
| [getHelloMessage()](#getHelloMessage--) | 获取或设置 HELO/EHLO 字符串。 |
| [getHost()](#getHost--) | 获取或设置主机名。 |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getPassword()](#getPassword--) | 获取或设置密码。 |
| [getPickupDirectoryLocation()](#getPickupDirectoryLocation--) | 获取或设置应用程序保存邮件以供本地 SMTP 服务器处理的目录。 |
| [getPort()](#getPort--) | 获取或设置端口。 |
| [getProxy()](#getProxy--) | 获取或设置客户端的代理 |
| [getSecurityOptions()](#getSecurityOptions--) | 邮件客户端的安全模式 |
| [getSmtpQueueLocation()](#getSmtpQueueLocation--) | 获取或设置应用程序保存邮件以通过 SMTP 队列发送处理的目录。 |
| [getSupportedAuthentication()](#getSupportedAuthentication--) | 获取服务器支持的身份验证类型的枚举 |
| [getSupportedEncryption()](#getSupportedEncryption--) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [getTimeout()](#getTimeout--) | 获取或设置邮件操作的超时时间 |
| [getTokenProvider()](#getTokenProvider--) | 获取或设置用于检索访问令牌的 TokenProvider。 |
| [getUseAuthentication()](#getUseAuthentication--) | 指示是否使用身份验证。 |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | 获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。 |
| [getUseMultiConnection()](#getUseMultiConnection--) | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。 |
| [getUsePipelining()](#getUsePipelining--) | 获取或设置指示是否启用流水线模式的对象。 |
| [getUseTnef()](#getUseTnef--) | 获取或设置一个布尔值，以控制是否以 TNEF 格式发送消息。 |
| [getUsername()](#getUsername--) | 获取或设置用户名。 |
| [hashCode()](#hashCode--) |  |
| [noop()](#noop--) | “No operation” 命令 |
| [noop(IConnection connection)](#noop-com.aspose.email.IConnection-) | “No operation” 命令 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | 将日志设置重置为默认值. |
| [send(IConnection connection, MailMessage message)](#send-com.aspose.email.IConnection-com.aspose.email.MailMessage-) | 发送指定的消息。 |
| [send(IConnection connection, MailMessage[] messages)](#send-com.aspose.email.IConnection-com.aspose.email.MailMessage...-) | 发送指定的消息。 |
| [send(IConnection connection, MailMessageCollection messages)](#send-com.aspose.email.IConnection-com.aspose.email.MailMessageCollection-) | 发送指定的消息集合。 |
| [send(IConnection connection, Iterable<MailMessage> messages)](#send-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--) | 发送指定的消息。 |
| [send(IConnection connection, String from, String recipients, String subject, String body)](#send-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 创建并发送指定的消息。 |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | 发送指定的消息。 |
| [send(MailMessage[] messages)](#send-com.aspose.email.MailMessage...-) | 发送指定的消息。 |
| [send(MailMessageCollection messages)](#send-com.aspose.email.MailMessageCollection-) | 发送指定的消息集合。 |
| [send(Iterable<MailMessage> messages)](#send-java.lang.Iterable-com.aspose.email.MailMessage--) | 发送指定的消息。 |
| [send(String from, String recipients, String subject, String body)](#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 创建并发送指定的消息。 |
| [sendToQueue(Iterable<MailMessage> messages)](#sendToQueue-java.lang.Iterable-com.aspose.email.MailMessage--) | 将消息追加到队列 |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | 获取或设置访问令牌。 |
| [setAllowedAuthentication(long value)](#setAllowedAuthentication-long-) | 获取或设置用户允许的身份验证类型枚举 |
| [setConnectionAsgmtMode(int value)](#setConnectionAsgmtMode-int-) | 获取或设置在多线程环境中定义连接分配模式的值。以下是连接类型：- 主连接是随邮件客户端一起创建和释放的连接，不能手动创建或释放。 |
| [setConnectionCheckupPeriod(int value)](#setConnectionCheckupPeriod-int-) | 连接检查周期（毫秒）。 |
| [setConnectionsQuantity(int value)](#setConnectionsQuantity-int-) | 获取或设置多连接模式下的连接数量 |
| [setDeliveryMethod(int value)](#setDeliveryMethod-int-) | 获取或设置投递方式。 |
| [setEnableLogger(boolean value)](#setEnableLogger-boolean-) | 获取或设置允许启用/禁用日志记录器的值 |
| [setFailedSending(System.EventHandler<FailedMailMessageEventArgs> handler)](#setFailedSending-com.aspose.ms.System.EventHandler-com.aspose.email.FailedMailMessageEventArgs--) | 添加或移除 smtp 队列中发送失败操作的通知订阅者 |
| [setGreetingTimeout(int value)](#setGreetingTimeout-int-) | 获取或设置建立连接时使用的问候超时时间。 |
| [setHelloMessage(String value)](#setHelloMessage-java.lang.String-) | 获取或设置 HELO/EHLO 字符串。 |
| [setHost(String value)](#setHost-java.lang.String-) | 获取或设置主机名。 |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setLogFileName(String value, boolean showDebugLog)](#setLogFileName-java.lang.String-boolean-) | 获取或设置日志文件名 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 获取或设置密码。 |
| [setPickupDirectoryLocation(String value)](#setPickupDirectoryLocation-java.lang.String-) | 获取或设置应用程序保存邮件以供本地 SMTP 服务器处理的目录。 |
| [setPort(int value)](#setPort-int-) | 获取或设置端口。 |
| [setProxy(Proxy value)](#setProxy-com.aspose.email.Proxy-) | 获取或设置客户端的代理 |
| [setSecurityOptions(int value)](#setSecurityOptions-int-) | 邮件客户端的安全模式 |
| [setShowCredentialsInLog(boolean value)](#setShowCredentialsInLog-boolean-) | 设置指示是否在日志中显示凭据的值。 |
| [setSmtpQueueLocation(String value)](#setSmtpQueueLocation-java.lang.String-) | 获取或设置应用程序保存邮件以通过 SMTP 队列发送处理的目录。 |
| [setSocketsLayerVersion2(boolean value)](#setSocketsLayerVersion2-boolean-) | 设置指示是否使用套接字层版本 2 的值。 |
| [setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)](#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-) | 禁用套接字层版本 2 的 SSL 证书验证 |
| [setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)](#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-) | 为套接字层版本 2 设置 SSL 套接字工厂 |
| [setSucceededSending(System.EventHandler<MailMessageEventArgs> handler)](#setSucceededSending-com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--) | 添加或移除邮件发送成功的通知订阅者。 |
| [setSupportedEncryption(int value)](#setSupportedEncryption-int-) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [setSupportedEncryptionUnsafe(int value)](#setSupportedEncryptionUnsafe-int-) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置邮件操作的超时时间 |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | 获取或设置用于检索访问令牌的 TokenProvider。 |
| [setUseAuthentication(boolean value)](#setUseAuthentication-boolean-) | 指示是否使用身份验证。 |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | 获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。 |
| [setUseMultiConnection(int value)](#setUseMultiConnection-int-) | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。 |
| [setUsePipelining(PipeliningStatus value)](#setUsePipelining-com.aspose.email.PipeliningStatus-) | 获取或设置指示是否启用流水线模式的对象。 |
| [setUseTnef(boolean value)](#setUseTnef-boolean-) | 获取或设置一个布尔值，以控制是否以 TNEF 格式发送消息。 |
| [setUsername(String value)](#setUsername-java.lang.String-) | 获取或设置用户名。 |
| [toString()](#toString--) |  |
| [usePasswordQuotes(boolean value)](#usePasswordQuotes-boolean-) | 设置指示在包含特殊字符的登录密码语法中是否使用引号的值。 |
| [validateCredentials()](#validateCredentials--) | 执行凭据验证 |
| [validateCredentials(IConnection connection)](#validateCredentials-com.aspose.email.IConnection-) | 执行凭据验证 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SmtpClient() {#SmtpClient--}
```
public SmtpClient()
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

### SmtpClient(String host) {#SmtpClient-java.lang.String-}
```
public SmtpClient(String host)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |

### SmtpClient(String host, short securityOptions) {#SmtpClient-java.lang.String-short-}
```
public SmtpClient(String host, short securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| securityOptions | short | 邮件客户端的安全模式 |

### SmtpClient(String host, int port) {#SmtpClient-java.lang.String-int-}
```
public SmtpClient(String host, int port)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |

### SmtpClient(String host, int port, int securityOptions) {#SmtpClient-java.lang.String-int-int-}
```
public SmtpClient(String host, int port, int securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |
| securityOptions | int | 邮件客户端的安全模式 |

### SmtpClient(String host, String username, String password) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-}
```
public SmtpClient(String host, String username, String password)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| username | java.lang.String | 用户名。 |
| 密码 | java.lang.String | 密码。 |

### SmtpClient(String host, String username, String password, int securityOptions) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-int-}
```
public SmtpClient(String host, String username, String password, int securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| username | java.lang.String | 用户名。 |
| 密码 | java.lang.String | 密码。 |
| securityOptions | int | 邮件客户端的安全模式 |

### SmtpClient(String host, int port, String username, String password) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-}
```
public SmtpClient(String host, int port, String username, String password)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |
| username | java.lang.String | 用户名。 |
| 密码 | java.lang.String | 密码。 |

### SmtpClient(String host, int port, String username, String password, int securityOptions) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-int-}
```
public SmtpClient(String host, int port, String username, String password, int securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |
| username | java.lang.String | 用户名。 |
| 密码 | java.lang.String | 密码。 |
| securityOptions | int | 邮件客户端的安全模式 |

### SmtpClient(String host, String username, String authInfo, boolean useOAuth) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-}
```
public SmtpClient(String host, String username, String authInfo, boolean useOAuth)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| username | java.lang.String | 用户名。 |
| authInfo | java.lang.String | 用户密码或 XOAUTH2 访问令牌 |
| useOAuth | boolean | 定义是否使用 SASL XOAUTH2 机制登录服务器 |

### SmtpClient(String host, String username, String authInfo, boolean useOAuth, int securityOptions) {#SmtpClient-java.lang.String-java.lang.String-java.lang.String-boolean-int-}
```
public SmtpClient(String host, String username, String authInfo, boolean useOAuth, int securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| username | java.lang.String | 用户名。 |
| authInfo | java.lang.String | 用户密码或 XOAUTH2 访问令牌 |
| useOAuth | boolean | 定义是否使用 SASL XOAUTH2 机制登录服务器 |
| securityOptions | int | 邮件客户端的安全模式 |

### SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-}
```
public SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |
| username | java.lang.String | 用户名。 |
| authInfo | java.lang.String | 用户密码或 XOAUTH2 访问令牌 |
| useOAuth | boolean | 定义是否使用 SASL XOAUTH2 机制登录服务器 |

### SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions) {#SmtpClient-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-}
```
public SmtpClient(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |
| username | java.lang.String | 用户名。 |
| authInfo | java.lang.String | 用户密码或 XOAUTH2 访问令牌 |
| useOAuth | boolean | 定义是否使用 SASL XOAUTH2 机制登录服务器 |
| securityOptions | int | 邮件客户端的安全模式 |

### SmtpClient(String host, String username, ITokenProvider tokenProvider) {#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-}
```
public SmtpClient(String host, String username, ITokenProvider tokenProvider)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| username | java.lang.String | 用户名。 |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider 用于检索访问令牌。 |

### SmtpClient(String host, String username, ITokenProvider tokenProvider, int securityOptions) {#SmtpClient-java.lang.String-java.lang.String-com.aspose.email.ITokenProvider-int-}
```
public SmtpClient(String host, String username, ITokenProvider tokenProvider, int securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| username | java.lang.String | 用户名。 |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider 用于检索访问令牌。 |
| securityOptions | int | 邮件客户端的安全模式 |

### SmtpClient(String host, int port, String username, ITokenProvider tokenProvider) {#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-}
```
public SmtpClient(String host, int port, String username, ITokenProvider tokenProvider)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |
| username | java.lang.String | 用户名。 |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider 用于检索访问令牌。 |

### SmtpClient(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions) {#SmtpClient-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-}
```
public SmtpClient(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)
```


初始化 [SmtpClient](../../com.aspose.email/smtpclient) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 用于 SMTP 的主机名称。 |
| 端口 | int | 用于 SMTP 的端口。 |
| username | java.lang.String | 用户名。 |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider 用于检索访问令牌。 |
| securityOptions | int | 邮件客户端的安全模式 |

### beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message) {#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback) {#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(IConnection connection, String sender, String recipient, MailMessage message) {#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, String recipient, MailMessage message)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback) {#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(IConnection connection, String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(String sender, MailAddressCollection recipients, MailMessage message) {#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(String sender, MailAddressCollection recipients, MailMessage message)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback) {#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(String sender, MailAddressCollection recipients, MailMessage message, System.AsyncCallback callback, Object state)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(String sender, String recipient, MailMessage message) {#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginForward(String sender, String recipient, MailMessage message)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback) {#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state) {#beginForward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginForward(String sender, String recipient, MailMessage message, System.AsyncCallback callback, Object state)
```


开始异步转发电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop() {#beginNoop--}
```
public final System.IAsyncResult beginNoop()
```


开始执行 'No operation' 命令

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(IConnection connection) {#beginNoop-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginNoop(IConnection connection)
```


开始执行 'No operation' 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(IConnection connection, System.AsyncCallback callback) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback)
```


开始执行 'No operation' 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(IConnection connection, System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback, Object state)
```


开始执行 'No operation' 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(System.AsyncCallback callback) {#beginNoop-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback)
```


开始执行 'No operation' 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback, Object state)
```


开始执行 'No operation' 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, MailMessage message) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage message)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示一封电子邮件 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示一封电子邮件 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage message, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示一封电子邮件 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, MailMessage[] messages) {#beginSend-com.aspose.email.IConnection-com.aspose.email.MailMessage...-}
```
public final System.IAsyncResult beginSend(IConnection connection, MailMessage[] messages)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | 表示要发送的电子邮件的 MailMessage 数组。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, Iterable<MailMessage> messages) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | 引用在邮件发送后要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | 引用在邮件发送后要调用的方法。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | 引用在邮件发送后要调用的方法。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, String from, String recipients, String subject, String body) {#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final System.IAsyncResult beginSend(IConnection connection, String from, String recipients, String subject, String body)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback) {#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(IConnection connection, String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(MailMessage message) {#beginSend-com.aspose.email.MailMessage-}
```
public final System.IAsyncResult beginSend(MailMessage message)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示一封电子邮件 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(MailMessage message, System.AsyncCallback callback) {#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(MailMessage message, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示一封电子邮件 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(MailMessage message, System.AsyncCallback callback, Object state) {#beginSend-com.aspose.email.MailMessage-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(MailMessage message, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示一封电子邮件 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(MailMessage[] messages) {#beginSend-com.aspose.email.MailMessage...-}
```
public final System.IAsyncResult beginSend(MailMessage[] messages)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | 表示要发送的电子邮件的 MailMessage 数组。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(Iterable<MailMessage> messages) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback, Object state) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | 引用在邮件发送后要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | 引用在邮件发送后要调用的方法。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state) {#beginSend-java.lang.Iterable-com.aspose.email.MailMessage--com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(Iterable<MailMessage> messages, System.EventHandler<MailMessageEventArgs> messageSentDelegate, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 表示要发送的电子邮件的 MailMessage 数组。 |
| messageSentDelegate | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> | 引用在邮件发送后要调用的方法。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(String from, String recipients, String subject, String body) {#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final System.IAsyncResult beginSend(String from, String recipients, String subject, String body)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback) {#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state) {#beginSend-java.lang.String-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSend(String from, String recipients, String subject, String body, System.AsyncCallback callback, Object state)
```


开始异步发送电子邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSendQueue() {#beginSendQueue--}
```
public final System.IAsyncResult beginSendQueue()
```


开始执行 'No operation' 命令

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSendQueue(System.AsyncCallback callback) {#beginSendQueue-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSendQueue(System.AsyncCallback callback)
```


开始执行 'No operation' 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSendQueue(System.AsyncCallback callback, Object state) {#beginSendQueue-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSendQueue(System.AsyncCallback callback, Object state)
```


开始执行 'No operation' 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials() {#beginValidateCredentials--}
```
public final System.IAsyncResult beginValidateCredentials()
```


开始执行凭据验证

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(IConnection connection) {#beginValidateCredentials-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback, Object state)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### bindIPEndPoint(BindIPEndPointHandler handler) {#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void bindIPEndPoint(BindIPEndPointHandler handler)
```


将 Socket 与本地端点关联。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### cancelAsyncOperation(System.IAsyncResult asyncResult) {#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-}
```
public final void cancelAsyncOperation(System.IAsyncResult asyncResult)
```


取消异步操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 定义要取消的异步操作。 |

### close() {#close--}
```
public void close()
```




### connectIPEndPoint(BindIPEndPointHandler handler) {#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void connectIPEndPoint(BindIPEndPointHandler handler)
```


将 Socket 与远程端点关联。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### createConnection() {#createConnection--}
```
public IConnection createConnection()
```


为未关联线程的操作创建新的独立连接（非默认连接）。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### createConnection(boolean createAsDefaultConnection) {#createConnection-boolean-}
```
public IConnection createConnection(boolean createAsDefaultConnection)
```


为操作创建新的（默认或独立）连接。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| createAsDefaultConnection | boolean | 指示是否必须为当前线程创建默认连接 |

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### dispose() {#dispose--}
```
public void dispose()
```


完成与服务器的所有操作。

### endBeginSendQueue(System.IAsyncResult asyncResult) {#endBeginSendQueue-com.aspose.ms.System.IAsyncResult-}
```
public final void endBeginSendQueue(System.IAsyncResult asyncResult)
```


等待挂起的异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endForward(System.IAsyncResult asyncResult) {#endForward-com.aspose.ms.System.IAsyncResult-}
```
public final void endForward(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endNoop(System.IAsyncResult asyncResult) {#endNoop-com.aspose.ms.System.IAsyncResult-}
```
public final void endNoop(System.IAsyncResult asyncResult)
```


等待挂起的异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endSend(System.IAsyncResult asyncResult) {#endSend-com.aspose.ms.System.IAsyncResult-}
```
public final void endSend(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endValidateCredentials(System.IAsyncResult asyncResult) {#endValidateCredentials-com.aspose.ms.System.IAsyncResult-}
```
public final boolean endValidateCredentials(System.IAsyncResult asyncResult)
```


等待挂起的异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
boolean - 如果身份验证成功则为 True，否则为 false。
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### forward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message) {#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final void forward(IConnection connection, String sender, MailAddressCollection recipients, MailMessage message)
```


将指定的消息转发给收件人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

### forward(IConnection connection, String sender, MailAddressCollection recipients, InputStream messageStream) {#forward-com.aspose.email.IConnection-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-}
```
public final void forward(IConnection connection, String sender, MailAddressCollection recipients, InputStream messageStream)
```


将指定的消息转发给收件人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| messageStream | java.io.InputStream | 表示 eml 格式邮件的流。 |

### forward(IConnection connection, String sender, String recipient, MailMessage message) {#forward-com.aspose.email.IConnection-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final void forward(IConnection connection, String sender, String recipient, MailMessage message)
```


将指定的消息转发给收件人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

### forward(String sender, MailAddressCollection recipients, MailMessage message) {#forward-java.lang.String-com.aspose.email.MailAddressCollection-com.aspose.email.MailMessage-}
```
public final void forward(String sender, MailAddressCollection recipients, MailMessage message)
```


将指定的消息转发给收件人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

### forward(String sender, MailAddressCollection recipients, InputStream messageStream) {#forward-java.lang.String-com.aspose.email.MailAddressCollection-java.io.InputStream-}
```
public final void forward(String sender, MailAddressCollection recipients, InputStream messageStream)
```


将指定的消息转发给收件人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipients | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 转发邮件的收件人。 |
| messageStream | java.io.InputStream | 表示 eml 格式邮件的流。 |

### forward(String sender, String recipient, MailMessage message) {#forward-java.lang.String-java.lang.String-com.aspose.email.MailMessage-}
```
public final void forward(String sender, String recipient, MailMessage message)
```


将指定的消息转发给收件人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | java.lang.String | 转发邮件的发件人。 |
| recipient | java.lang.String | 转发邮件的收件人。 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 用于转发的邮件。 |

### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


获取或设置访问令牌。

Value: 表示访问令牌的字符串。

**Returns:**
java.lang.String
### getAllowedAuthentication() {#getAllowedAuthentication--}
```
public final long getAllowedAuthentication()
```


获取或设置用户允许的身份验证类型枚举

**Returns:**
long
### getCapabilities() {#getCapabilities--}
```
public String[] getCapabilities()
```


获取功能。

**Returns:**
java.lang.String[]
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientCertificates() {#getClientCertificates--}
```
public System.Security.Cryptography.X509Certificates.X509CertificateCollection getClientCertificates()
```


包含客户端证书集合

**Returns:**
com.aspose.ms.System.Security.Cryptography.X509Certificates.X509CertificateCollection
### getConnectionAsgmtMode() {#getConnectionAsgmtMode--}
```
public int getConnectionAsgmtMode()
```


获取或设置定义多线程环境中连接分配模式的值 以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。 可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建这些连接。 如果未使用默认连接（取决于连接分配模式），则会隐式使用主连接代替它。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。 以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。如果未创建默认连接，或连接未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法会隐式使用它。如果未创建默认连接，则使用主连接处理该线程中调用的所有电子邮件客户端方法。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接也非默认连接），必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某个线程尚未创建默认连接（首次调用电子邮件客户端方法时），电子邮件客户端会在执行首次操作前为该线程隐式创建默认连接。用户无法使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当线程的默认连接被创建后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接。

**Returns:**
int
### getConnectionCheckupPeriod() {#getConnectionCheckupPeriod--}
```
public int getConnectionCheckupPeriod()
```


连接检查的周期（毫秒）。默认值为 5 分钟。

**Returns:**
int
### getConnectionState() {#getConnectionState--}
```
public final int getConnectionState()
```


获取连接的当前状态。

**Returns:**
int
### getConnectionsQuantity() {#getConnectionsQuantity--}
```
public int getConnectionsQuantity()
```


获取或设置多连接模式下的连接数量

**Returns:**
int
### getCurrentConnection() {#getCurrentConnection--}
```
public IConnection getCurrentConnection()
```


根据 ConnectionAsgmtMode 选项获取当前连接

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getDefaultPort() {#getDefaultPort--}
```
public int getDefaultPort()
```


获取客户端的默认端口

**Returns:**
int
### getDeliveryMethod() {#getDeliveryMethod--}
```
public final int getDeliveryMethod()
```


获取或设置投递方式。

值：指示邮件投递方式的 SmtpDeliveryMethod。

**Returns:**
int
### getEnableLogger() {#getEnableLogger--}
```
public final boolean getEnableLogger()
```


获取或设置允许启用/禁用日志记录器的值

**Returns:**
boolean
### getGreetingTimeout() {#getGreetingTimeout--}
```
public final int getGreetingTimeout()
```


获取或设置在建立连接时使用的问候超时。请注意，问候超时不能为无限。电子邮件客户端可能会执行足够长的操作。为了限制操作时间，用户必须使用 EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)) 属性。此属性的值必须具有较长的间隔，以免阻止长时间操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会花费很长时间。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到建立连接。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时达到问候字符串，客户端会转到下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，并缩短自动连接建立的时间。

值：问候超时（毫秒）

**Returns:**
int
### getHelloMessage() {#getHelloMessage--}
```
public final String getHelloMessage()
```


获取或设置 HELO/EHLO 字符串。

**Returns:**
java.lang.String
### getHost() {#getHost--}
```
public String getHost()
```


获取或设置主机名。

值：主机名。

**Returns:**
java.lang.String
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


获取或设置日志文件名

**Returns:**
java.lang.String
### getPassword() {#getPassword--}
```
public String getPassword()
```


获取或设置密码。密码限制由服务器实现决定，客户端连接的服务器决定。

值：表示密码的字符串。

**Returns:**
java.lang.String
### getPickupDirectoryLocation() {#getPickupDirectoryLocation--}
```
public final String getPickupDirectoryLocation()
```


获取或设置应用程序保存待本地 SMTP 服务器处理的邮件的目录。请注意：仅允许使用绝对路径。

值：表示收件目录的字符串

**Returns:**
java.lang.String
### getPort() {#getPort--}
```
public int getPort()
```


获取或设置端口。

值：端口号。

**Returns:**
int
### getProxy() {#getProxy--}
```
public Proxy getProxy()
```


获取或设置客户端的代理

**Returns:**
[Proxy](../../com.aspose.email/proxy)
### getSecurityOptions() {#getSecurityOptions--}
```
public int getSecurityOptions()
```


邮件客户端的安全模式

**Returns:**
int
### getSmtpQueueLocation() {#getSmtpQueueLocation--}
```
public final String getSmtpQueueLocation()
```


获取或设置应用程序保存待在 SMTP 队列中发送的邮件的目录。请注意：仅允许使用绝对路径。

值：表示收件目录的字符串

**Returns:**
java.lang.String
### getSupportedAuthentication() {#getSupportedAuthentication--}
```
public final long getSupportedAuthentication()
```


获取服务器支持的身份验证类型的枚举

**Returns:**
long
### getSupportedEncryption() {#getSupportedEncryption--}
```
public int getSupportedEncryption()
```


定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果某些协议版本不受当前框架版本支持，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) 文档以获取更多详细信息。如果您想在不进行兼容性检查的情况下设置加密协议，请使用 \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int) 方法。默认值为：Tls | Tls11 | Tls12 | Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本）

**Returns:**
int
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


获取或设置邮件操作的超时时间

值：超时（毫秒）

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public final ITokenProvider getTokenProvider()
```


获取或设置用于检索访问令牌的 TokenProvider。

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### getUseAuthentication() {#getUseAuthentication--}
```
public boolean getUseAuthentication()
```


指示是否使用身份验证。

**Returns:**
boolean
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Returns:**
boolean
### getUseDefaultCredentials() {#getUseDefaultCredentials--}
```
public boolean getUseDefaultCredentials()
```


获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。

**Returns:**
boolean
### getUseMultiConnection() {#getUseMultiConnection--}
```
public int getUseMultiConnection()
```


获取或设置一个值，指示客户端在高负载操作时是否必须使用多个连接。请注意，使用此模式不一定会提升性能。

**Returns:**
int
### getUsePipelining() {#getUsePipelining--}
```
public PipeliningStatus getUsePipelining()
```


获取或设置指示是否启用流水线模式的对象。

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus)
### getUseTnef() {#getUseTnef--}
```
public final boolean getUseTnef()
```


获取或设置一个布尔值，以控制邮件是否以 TNEF 格式发送。注意，当加载的邮件包含 tnef 时，邮件将以 TNEF 格式发送。

**Returns:**
boolean
### getUsername() {#getUsername--}
```
public String getUsername()
```


获取或设置用户名。

值：用户名字符串。

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### noop() {#noop--}
```
public void noop()
```


“No operation” 命令

### noop(IConnection connection) {#noop-com.aspose.email.IConnection-}
```
public void noop(IConnection connection)
```


“No operation” 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### resetLogSettings() {#resetLogSettings--}
```
public final void resetLogSettings()
```


将日志设置重置为默认值.

### send(IConnection connection, MailMessage message) {#send-com.aspose.email.IConnection-com.aspose.email.MailMessage-}
```
public final void send(IConnection connection, MailMessage message)
```


发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示电子邮件的 MailMessage 对象。 |

### send(IConnection connection, MailMessage[] messages) {#send-com.aspose.email.IConnection-com.aspose.email.MailMessage...-}
```
public final void send(IConnection connection, MailMessage[] messages)
```


发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | 表示要发送的电子邮件的 MailMessage 数组。 |

### send(IConnection connection, MailMessageCollection messages) {#send-com.aspose.email.IConnection-com.aspose.email.MailMessageCollection-}
```
public final void send(IConnection connection, MailMessageCollection messages)
```


发送指定的消息集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| messages | [MailMessageCollection](../../com.aspose.email/mailmessagecollection) | 邮件集合。 |

### send(IConnection connection, Iterable<MailMessage> messages) {#send-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final void send(IConnection connection, Iterable<MailMessage> messages)
```


发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 支持邮件迭代的 IEnumerator。 |

### send(IConnection connection, String from, String recipients, String subject, String body) {#send-com.aspose.email.IConnection-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final void send(IConnection connection, String from, String recipients, String subject, String body)
```


创建并发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |

### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public final void send(MailMessage message)
```


发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示电子邮件的 MailMessage 对象。 |

### send(MailMessage[] messages) {#send-com.aspose.email.MailMessage...-}
```
public final void send(MailMessage[] messages)
```


发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | 表示要发送的电子邮件的 MailMessage 数组。 |

### send(MailMessageCollection messages) {#send-com.aspose.email.MailMessageCollection-}
```
public final void send(MailMessageCollection messages)
```


发送指定的消息集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messages | [MailMessageCollection](../../com.aspose.email/mailmessagecollection) | 邮件集合。 |

### send(Iterable<MailMessage> messages) {#send-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final void send(Iterable<MailMessage> messages)
```


发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 支持邮件迭代的 IEnumerator。 |

### send(String from, String recipients, String subject, String body) {#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public final void send(String from, String recipients, String subject, String body)
```


创建并发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | java.lang.String | 包含发件人地址的字符串。 |
| recipients | java.lang.String | 包含收件人地址的字符串。 |
| 主题 | java.lang.String | 邮件的主题。 |
| 正文 | java.lang.String | 邮件的正文。 |

### sendToQueue(Iterable<MailMessage> messages) {#sendToQueue-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public final void sendToQueue(Iterable<MailMessage> messages)
```


将消息追加到队列

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 待发送的 MailMessages |

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public void setAccessToken(String value)
```


获取或设置访问令牌。

Value: 表示访问令牌的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setAllowedAuthentication(long value) {#setAllowedAuthentication-long-}
```
public final void setAllowedAuthentication(long value)
```


获取或设置用户允许的身份验证类型枚举

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | long |  |

### setConnectionAsgmtMode(int value) {#setConnectionAsgmtMode-int-}
```
public void setConnectionAsgmtMode(int value)
```


获取或设置定义多线程环境中连接分配模式的值 以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。 可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建这些连接。 如果未使用默认连接（取决于连接分配模式），则会隐式使用主连接代替它。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。 以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。如果未创建默认连接，或连接未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法会隐式使用它。如果未创建默认连接，则使用主连接处理该线程中调用的所有电子邮件客户端方法。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接也非默认连接），必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某个线程尚未创建默认连接（首次调用电子邮件客户端方法时），电子邮件客户端会在执行首次操作前为该线程隐式创建默认连接。用户无法使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当线程的默认连接被创建后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setConnectionCheckupPeriod(int value) {#setConnectionCheckupPeriod-int-}
```
public void setConnectionCheckupPeriod(int value)
```


连接检查的周期（毫秒）。默认值为 5 分钟。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setConnectionsQuantity(int value) {#setConnectionsQuantity-int-}
```
public void setConnectionsQuantity(int value)
```


获取或设置多连接模式下的连接数量

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setDeliveryMethod(int value) {#setDeliveryMethod-int-}
```
public final void setDeliveryMethod(int value)
```


获取或设置投递方式。

值：指示邮件投递方式的 SmtpDeliveryMethod。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setEnableLogger(boolean value) {#setEnableLogger-boolean-}
```
public final void setEnableLogger(boolean value)
```


获取或设置允许启用/禁用日志记录器的值

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setFailedSending(System.EventHandler<FailedMailMessageEventArgs> handler) {#setFailedSending-com.aspose.ms.System.EventHandler-com.aspose.email.FailedMailMessageEventArgs--}
```
public void setFailedSending(System.EventHandler<FailedMailMessageEventArgs> handler)
```


添加或移除 smtp 队列中发送失败操作的通知订阅者

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| handler | com.aspose.ms.System.EventHandler<com.aspose.email.FailedMailMessageEventArgs> |  |

### setGreetingTimeout(int value) {#setGreetingTimeout-int-}
```
public final void setGreetingTimeout(int value)
```


获取或设置在建立连接时使用的问候超时。请注意，问候超时不能为无限。电子邮件客户端可能会执行足够长的操作。为了限制操作时间，用户必须使用 EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)) 属性。此属性的值必须具有较长的间隔，以免阻止长时间操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会花费很长时间。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到建立连接。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时达到问候字符串，客户端会转到下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，并缩短自动连接建立的时间。

值：问候超时（毫秒）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setHelloMessage(String value) {#setHelloMessage-java.lang.String-}
```
public final void setHelloMessage(String value)
```


获取或设置 HELO/EHLO 字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setHost(String value) {#setHost-java.lang.String-}
```
public void setHost(String value)
```


获取或设置主机名。

值：主机名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 日志文件名 |

### setLogFileName(String value, boolean showDebugLog) {#setLogFileName-java.lang.String-boolean-}
```
public final void setLogFileName(String value, boolean showDebugLog)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 日志文件名 |
| showDebugLog | boolean | 指示是否应显示调试日志 |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```


获取或设置密码。密码限制由服务器实现决定，客户端连接的服务器决定。

值：表示密码的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPickupDirectoryLocation(String value) {#setPickupDirectoryLocation-java.lang.String-}
```
public final void setPickupDirectoryLocation(String value)
```


获取或设置应用程序保存待本地 SMTP 服务器处理的邮件的目录。请注意：仅允许使用绝对路径。

值：表示收件目录的字符串

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPort(int value) {#setPort-int-}
```
public void setPort(int value)
```


获取或设置端口。

值：端口号。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setProxy(Proxy value) {#setProxy-com.aspose.email.Proxy-}
```
public void setProxy(Proxy value)
```


获取或设置客户端的代理

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Proxy](../../com.aspose.email/proxy) |  |

### setSecurityOptions(int value) {#setSecurityOptions-int-}
```
public void setSecurityOptions(int value)
```


邮件客户端的安全模式

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setShowCredentialsInLog(boolean value) {#setShowCredentialsInLog-boolean-}
```
public static void setShowCredentialsInLog(boolean value)
```


设置值，指示是否应在日志中显示 Credentials。默认情况下为 False。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果应在日志中显示 Credentials，则为 True。 |

### setSmtpQueueLocation(String value) {#setSmtpQueueLocation-java.lang.String-}
```
public final void setSmtpQueueLocation(String value)
```


获取或设置应用程序保存待在 SMTP 队列中发送的邮件的目录。请注意：仅允许使用绝对路径。

值：表示收件目录的字符串

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setSocketsLayerVersion2(boolean value) {#setSocketsLayerVersion2-boolean-}
```
public static void setSocketsLayerVersion2(boolean value)
```


设置值，指示是否使用 Sockets Layer 版本 2。默认情况下使用 Sockets Layer 版本 2。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果应使用 Sockets Layer 版本 1，则为 False。 |

### setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value) {#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-}
```
public static void setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)
```


禁用套接字层版本 2 的 SSL 证书验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value) {#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-}
```
public static void setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)
```


为套接字层版本 2 设置 SSL 套接字工厂

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | javax.net.ssl.SSLSocketFactory |  |

### setSucceededSending(System.EventHandler<MailMessageEventArgs> handler) {#setSucceededSending-com.aspose.ms.System.EventHandler-com.aspose.email.MailMessageEventArgs--}
```
public void setSucceededSending(System.EventHandler<MailMessageEventArgs> handler)
```


添加或移除邮件发送成功通知的订阅者。请注意，通知将在其他线程中触发，因此您应实现线程安全的事件处理程序。还要注意，此事件对邮件客户端实例是通用的，如果客户端以多连接模式运行，所有连接的消息都将通过此事件处理。因此，客户必须在代码中分析事件消息，以了解哪个消息对应哪个操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| handler | com.aspose.ms.System.EventHandler<com.aspose.email.MailMessageEventArgs> |  |

### setSupportedEncryption(int value) {#setSupportedEncryption-int-}
```
public void setSupportedEncryption(int value)
```


定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果某些协议版本不受当前框架版本支持，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) 文档以获取更多详细信息。如果您想在不进行兼容性检查的情况下设置加密协议，请使用 \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int) 方法。默认值为：Tls | Tls11 | Tls12 | Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSupportedEncryptionUnsafe(int value) {#setSupportedEncryptionUnsafe-int-}
```
public final void setSupportedEncryptionUnsafe(int value)
```


定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。使用 SupportedEncryption (\#getSupportedEncryption.getSupportedEncryption/\#setSupportedEncryption(int).setSupportedEncryption(int)) 属性，以安全地仅设置框架明确支持的协议。请注意，如果当前框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


获取或设置邮件操作的超时时间

值：超时（毫秒）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public final void setTokenProvider(ITokenProvider value)
```


获取或设置用于检索访问令牌的 TokenProvider。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

### setUseAuthentication(boolean value) {#setUseAuthentication-boolean-}
```
public void setUseAuthentication(boolean value)
```


指示是否使用身份验证。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUseDefaultCredentials(boolean value) {#setUseDefaultCredentials-boolean-}
```
public void setUseDefaultCredentials(boolean value)
```


获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUseMultiConnection(int value) {#setUseMultiConnection-int-}
```
public void setUseMultiConnection(int value)
```


获取或设置一个值，指示客户端在高负载操作时是否必须使用多个连接。请注意，使用此模式不一定会提升性能。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setUsePipelining(PipeliningStatus value) {#setUsePipelining-com.aspose.email.PipeliningStatus-}
```
public void setUsePipelining(PipeliningStatus value)
```


获取或设置指示是否启用流水线模式的对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |  |

### setUseTnef(boolean value) {#setUseTnef-boolean-}
```
public final void setUseTnef(boolean value)
```


获取或设置一个布尔值，以控制邮件是否以 TNEF 格式发送。注意，当加载的邮件包含 tnef 时，邮件将以 TNEF 格式发送。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUsername(String value) {#setUsername-java.lang.String-}
```
public void setUsername(String value)
```


获取或设置用户名。

值：用户名字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### usePasswordQuotes(boolean value) {#usePasswordQuotes-boolean-}
```
public static void usePasswordQuotes(boolean value)
```


设置一个值，指示在包含特殊字符的登录密码语法中是否应使用引号。默认情况下为 True。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果登录密码语法中不应使用引号，则为 False。 |

### validateCredentials() {#validateCredentials--}
```
public boolean validateCredentials()
```


执行凭据验证

**Returns:**
boolean - 如果身份验证成功则为 True，否则为 false。
### validateCredentials(IConnection connection) {#validateCredentials-com.aspose.email.IConnection-}
```
public final boolean validateCredentials(IConnection connection)
```


执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
boolean - 如果身份验证成功则为 True，否则为 false。
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

