---
title: "类 SmtpClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Smtp.SmtpClient 类。表示一个 SMTP 简单邮件传输协议客户端，用于向指定的 SMTP 服务器发送电子邮件。"
type: docs
weight: 15950
url: /zh/net/aspose.email.clients.smtp/smtpclient/
---
## SmtpClient class

表示一个 SMTP（简单邮件传输协议）客户端，用于将电子邮件发送到指定的 SMTP 服务器。

```csharp
public sealed class SmtpClient : EmailClient, IAsyncSmtpClient, IMailTransferAgent
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SmtpClient](smtpclient/#constructor)() | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_1)(string) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_3)(string, int) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_2)(string, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_4)(string, int, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_12)(string, string, ITokenProvider) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_14)(string, string, string) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_5)(string, int, string, ITokenProvider) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_7)(string, int, string, string) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_13)(string, string, ITokenProvider, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_16)(string, string, string, bool) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_15)(string, string, string, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_6)(string, int, string, ITokenProvider, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_9)(string, int, string, string, bool) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_11)(string, int, string, string, RemoteCertificateValidationCallback) | 初始化 `SmtpClient` 类的新实例 |
| [SmtpClient](smtpclient/#constructor_8)(string, int, string, string, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_17)(string, string, string, bool, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |
| [SmtpClient](smtpclient/#constructor_10)(string, int, string, string, bool, SecurityOptions) | 初始化 `SmtpClient` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AccessToken](../../aspose.email.clients/emailclient/accesstoken/) { get; set; } | 获取或设置访问令牌。 |
| [AllowedAuthentication](../../aspose.email.clients.smtp/smtpclient/allowedauthentication/) { get; set; } | 获取或设置用户允许的身份验证类型的枚举 |
| virtual [ClientCertificates](../../aspose.email.clients/emailclient/clientcertificates/) { get; } | 包含客户端证书的集合 |
| virtual [ConnectionAsgmtMode](../../aspose.email.clients/emailclient/connectionasgmtmode/) { get; set; } | 获取或设置定义多线程环境中连接分配模式的值。以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。这些连接可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建。如果默认连接未被使用（取决于连接分配模式），则会隐式使用主连接。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。若默认连接未创建或未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法都会隐式使用它。如果未为线程创建默认连接，则在该线程中调用的所有电子邮件客户端方法都会使用主连接。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某线程尚未创建默认连接（首次调用电子邮件客户端方法），电子邮件客户端将在执行首次操作前为该线程隐式创建默认连接。用户不能使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当为线程创建默认连接后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接。 |
| virtual [ConnectionCheckupPeriod](../../aspose.email.clients/emailclient/connectioncheckupperiod/) { get; set; } | 连接检查周期（毫秒）。默认值为 5 分钟。 |
| virtual [ConnectionsQuantity](../../aspose.email.clients/emailclient/connectionsquantity/) { get; set; } | 获取或设置多连接模式下的连接数量 |
| [ConnectionState](../../aspose.email.clients/emailclient/connectionstate/) { get; } | 获取连接的当前状态。 |
| virtual [CurrentConnection](../../aspose.email.clients/emailclient/currentconnection/) { get; } | 根据 ConnectionAsgmtMode 选项获取当前连接。 |
| override [DefaultPort](../../aspose.email.clients.smtp/smtpclient/defaultport/) { get; } | 获取客户端的默认端口。 |
| [DeliveryMethod](../../aspose.email.clients.smtp/smtpclient/deliverymethod/) { get; set; } | 获取或设置投递方式。 |
| [EnableLogger](../../aspose.email.clients/emailclient/enablelogger/) { get; set; } | 获取或设置允许启用/禁用日志记录器的值。 |
| [GreetingTimeout](../../aspose.email.clients/emailclient/greetingtimeout/) { get; set; } | 获取或设置在建立连接时使用的问候超时。请注意，问候超时不能为无限。电子邮件客户端可能会执行相当长的操作。为了限制操作时间，用户必须使用 [`Timeout`](../../aspose.email.clients/emailclient/timeout/) 属性。该属性的值必须具有较长的间隔，以免阻止长时间操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会耗时很长。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到建立连接。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时触发问候字符串，客户端才会转到下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，从而缩短自动连接建立的时间。 |
| [HelloMessage](../../aspose.email.clients.smtp/smtpclient/hellomessage/) { get; set; } | 获取或设置 HELO/EHLO 字符串。 |
| virtual [Host](../../aspose.email.clients/emailclient/host/) { get; set; } | 获取或设置主机名。 |
| [LogFileName](../../aspose.email.clients/emailclient/logfilename/) { get; set; } | 获取或设置日志文件名。 |
| virtual [Password](../../aspose.email.clients/emailclient/password/) { get; set; } | 获取或设置密码。密码限制由服务器实现（即客户端连接的服务器）定义。 |
| [PickupDirectoryLocation](../../aspose.email.clients.smtp/smtpclient/pickupdirectorylocation/) { get; set; } | 获取或设置应用程序保存邮件消息以供本地 SMTP 服务器处理的目录。请注意：仅允许使用绝对路径。 |
| virtual [Port](../../aspose.email.clients/emailclient/port/) { get; set; } | 获取或设置端口。 |
| virtual [Proxy](../../aspose.email.clients/emailclient/proxy/) { get; set; } | 获取或设置客户端的代理。 |
| virtual [SecurityOptions](../../aspose.email.clients/emailclient/securityoptions/) { get; set; } | 邮件客户端的安全模式 |
| [SmtpQueueLocation](../../aspose.email.clients.smtp/smtpclient/smtpqueuelocation/) { get; set; } | 获取或设置应用程序保存邮件消息以在 SMTP 队列中发送处理的目录。请注意：仅允许使用绝对路径。 |
| [SupportedAuthentication](../../aspose.email.clients.smtp/smtpclient/supportedauthentication/) { get; } | 获取服务器支持的身份验证类型的枚举。 |
| virtual [SupportedEncryption](../../aspose.email.clients/emailclient/supportedencryption/) { get; set; } | 定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .NET Framework 支持的协议版本。如果某些协议版本未被您当前的 .NET Framework 版本支持，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [`EncryptionProtocols`](../../aspose.email.clients.base/encryptionprotocols/) 文档以获取更多详细信息。如果您想在不进行兼容性检查的情况下设置加密协议，请使用 [`SetSupportedEncryptionUnsafe`](../../aspose.email.clients/emailclient/setsupportedencryptionunsafe/) 方法。默认值为：Tls &#x7C; Tls11 &#x7C; Tls12 &#x7C; Tls13（前提是您当前的 .NET Framework 版本支持这些 TLS 版本）。 |
| [Timeout](../../aspose.email.clients/emailclient/timeout/) { get; set; } | 获取或设置邮件操作的超时时间。 |
| [TokenProvider](../../aspose.email.clients/emailclient/tokenprovider/) { get; set; } | 获取或设置允许检索访问令牌的 TokenProvider。 |
| virtual [UseAuthentication](../../aspose.email.clients/emailclient/useauthentication/) { get; set; } | 指示是否使用身份验证。 |
| [UseDateInLogFileName](../../aspose.email.clients/emailclient/usedateinlogfilename/) { get; set; } | 获取或设置指示是否在日志文件名中使用日期的值。 |
| override [UseDefaultCredentials](../../aspose.email.clients.smtp/smtpclient/usedefaultcredentials/) { get; set; } | 获取或设置控制是否在请求中发送 DefaultCredentials 的布尔值。 |
| virtual [UseMultiConnection](../../aspose.email.clients/emailclient/usemulticonnection/) { get; set; } | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。请注意，使用此模式不一定会提升性能。 |
| virtual [UsePipelining](../../aspose.email.clients/emailclient/usepipelining/) { get; set; } | 获取或设置指示是否启用流水线模式的对象。 |
| virtual [Username](../../aspose.email.clients/emailclient/username/) { get; set; } | 获取或设置用户名。 |
| [UseTnef](../../aspose.email.clients.smtp/smtpclient/usetnef/) { get; set; } | 获取或设置一个布尔值，用于控制消息是否以 TNEF 格式发送。注意，当加载的消息包含 tnef 时，消息将以 TNEF 格式发送。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/)() | 为未关联线程的操作创建新的独立连接（非默认连接）。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。 |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/)(bool) | 为操作创建新的（默认或独立）连接。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。 |
| virtual [Dispose](../../aspose.email.clients/emailclient/dispose/)() | 完成与服务器的所有操作。 |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_3)(string, MailAddressCollection, MailMessage) | 将指定的消息转发给收件人 |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_4)(string, MailAddressCollection, Stream) | 将指定的消息转发给收件人 |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_5)(string, string, MailMessage) | 将指定的消息转发给收件人 |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward)(IConnection, string, MailAddressCollection, MailMessage) | 将指定的消息转发给收件人 |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_1)(IConnection, string, MailAddressCollection, Stream) | 将指定的消息转发给收件人 |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_2)(IConnection, string, string, MailMessage) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_6)(string, MailAddressCollection, MailMessage) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_8)(string, MailAddressCollection, Stream) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_10)(string, string, MailMessage) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync)(IConnection, string, MailAddressCollection, MailMessage) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_2)(IConnection, string, MailAddressCollection, Stream) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_4)(IConnection, string, string, MailMessage) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_7)(string, MailAddressCollection, MailMessage, CancellationToken) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_9)(string, MailAddressCollection, Stream, CancellationToken) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_11)(string, string, MailMessage, CancellationToken) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_1)(IConnection, string, MailAddressCollection, MailMessage, CancellationToken) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_3)(IConnection, string, MailAddressCollection, Stream, CancellationToken) | 将指定的消息转发给收件人 |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_5)(IConnection, string, string, MailMessage, CancellationToken) | 将指定的消息转发给收件人 |
| virtual [GetCapabilities](../../aspose.email.clients/emailclient/getcapabilities/)() |  |
| override [Noop](../../aspose.email.clients.smtp/smtpclient/noop/#noop)() | 'No operation' 命令 |
| override [Noop](../../aspose.email.clients.smtp/smtpclient/noop/#noop_1)(IConnection) | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync)() | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync_3)(CancellationToken) | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync_1)(IConnection) | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync_2)(IConnection, CancellationToken) | 'No operation' 命令 |
| [ResetLogSettings](../../aspose.email.clients/emailclient/resetlogsettings/)() | 将日志设置重置为默认值。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_8)(IEnumerable&lt;MailMessage&gt;) | 发送指定的消息。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_5)(MailMessage) | 发送指定的消息。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_6)(MailMessageCollection) | 发送指定的消息集合。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_7)(params MailMessage[]) | 发送指定的消息。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_3)(IConnection, IEnumerable&lt;MailMessage&gt;) | 发送指定的消息。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send)(IConnection, MailMessage) | 发送指定的消息。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_1)(IConnection, MailMessageCollection) | 发送指定的消息集合。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_2)(IConnection, params MailMessage[]) | 发送指定的消息。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_9)(string, string, string, string) | 创建并发送指定的消息。 |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_4)(IConnection, string, string, string, string) | 创建并发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_16)(IEnumerable&lt;MailMessage&gt;) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_11)(MailMessage) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_13)(MailMessageCollection) | 发送指定的消息集合。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_15)(params MailMessage[]) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_10)(SmtpSend) |  |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_20)(CancellationToken, params MailMessage[]) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_5)(IConnection, IEnumerable&lt;MailMessage&gt;) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync)(IConnection, MailMessage) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_2)(IConnection, MailMessageCollection) | 发送指定的消息集合。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_4)(IConnection, params MailMessage[]) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_17)(IEnumerable&lt;MailMessage&gt;, CancellationToken) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_12)(MailMessage, CancellationToken) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_14)(MailMessageCollection, CancellationToken) | 发送指定的消息集合。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_9)(IConnection, CancellationToken, params MailMessage[]) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_6)(IConnection, IEnumerable&lt;MailMessage&gt;, CancellationToken) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_1)(IConnection, MailMessage, CancellationToken) | 发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_3)(IConnection, MailMessageCollection, CancellationToken) | 发送指定的消息集合。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_18)(string, string, string, string) | 创建并发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_7)(IConnection, string, string, string, string) | 创建并发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_19)(string, string, string, string, CancellationToken) | 创建并发送指定的消息。 |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_8)(IConnection, string, string, string, string, CancellationToken) | 创建并发送指定的消息。 |
| [SendToQueue](../../aspose.email.clients.smtp/smtpclient/sendtoqueue/)(IEnumerable&lt;MailMessage&gt;) | 将消息追加到队列 |
| [SetSupportedEncryptionUnsafe](../../aspose.email.clients/emailclient/setsupportedencryptionunsafe/)(EncryptionProtocols) | 定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。请使用 [`SupportedEncryption`](../../aspose.email.clients/emailclient/supportedencryption/) 属性来安全地仅设置 .net 框架明确支持的协议。请注意，如果您当前的 .net 框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。 |
| override [ValidateCredentials](../../aspose.email.clients.smtp/smtpclient/validatecredentials/#validatecredentials)() | 执行凭据验证 |
| [ValidateCredentials](../../aspose.email.clients.smtp/smtpclient/validatecredentials/#validatecredentials_1)(IConnection) | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync)() | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync_3)(CancellationToken) | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync_1)(IConnection) | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync_2)(IConnection, CancellationToken) | 执行凭据验证 |
| static [CreateAsync](../../aspose.email.clients.smtp/smtpclient/createasync/)(string, string, IAsyncTokenProvider, int, SecurityOptions, CancellationToken) | 创建 `SmtpClient` 类的新实例 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [BindIPEndPoint](../../aspose.email.clients/emailclient/bindipendpoint/) | 将 Socket 与本地端点关联。 |
| event [FailedSending](../../aspose.email.clients.smtp/smtpclient/failedsending/) | 添加或移除对 smtp 队列中发送失败操作的通知订阅者 |
| event [OnConnect](../../aspose.email.clients/emailclient/onconnect/) | 当客户端建立连接时，会触发 OnConnect 事件。 |
| event [SucceededSending](../../aspose.email.clients.smtp/smtpclient/succeededsending/) | 添加或移除对邮件发送成功的通知订阅者。请注意，通知将在其他线程中触发，因此您需要实现线程安全的事件处理程序。还需注意，此事件对邮件客户端实例是通用的，如果客户端以多连接模式运行，所有连接的消息都将通过此事件处理。因此，用户必须在代码中分析事件传递的消息，以了解哪个消息对应哪个操作。 |

## 备注

`SmtpClient` 类允许使用各种设置发送和转发电子邮件。消息可以包含纯文本或 HTML 正文，并支持发送给多个收件人。

## 示例

此示例演示如何创建 `SmtpClient` 实例以发送带有 HTML 正文的电子邮件。

[C#]

```csharp
// 创建 SmtpClient 实例并配置设置
var client = new SmtpClient
{
    Host = "mail.server.com",
    Username = "username",
    Password = "password",
    Port = 587,
    SecurityOptions = SecurityOptions.SSLExplicit
};

// 创建新的 MailMessage 实例
var eml = new MailMessage
{
    From = "from@domain.com",
    To = "to1@domain.com, to2@domain.com",
    Subject = "New message",
    HtmlBody = @"&lt;!DOCTYPE html&gt;&lt;html&gt;&lt;body&gt;&lt;p&gt;This is a new message created by Aspose.Email.&lt;/p&gt;&lt;/body&gt;&lt;/html&gt;"
};

// 使用 SmtpClient 发送消息
client.Send(eml);
```

[Visual Basic]

```csharp
' Create an instance of SmtpClient and configure settings
Dim client As New SmtpClient With {
    .Host = "mail.server.com",
    .Username = "username",
    .Password = "password",
    .Port = 587,
    .SecurityOptions = SecurityOptions.SSLExplicit
}

' Create a new MailMessage instance
Dim eml As New MailMessage With {
    .From = "from@domain.com",
    .To = "to1@domain.com, to2@domain.com",
    .Subject = "New message",
    .HtmlBody = @"&amp;lt;!DOCTYPE html&amp;gt;&amp;lt;html&amp;gt;&amp;lt;body&amp;gt;&amp;lt;p&amp;gt;This is a new message created by Aspose.Email.&amp;lt;/p&amp;gt;&amp;lt;/body&amp;gt;&amp;lt;/html&amp;gt;"
}

' Send the message using the SmtpClient
client.Send(eml)
```

### 另请参见

* class [EmailClient](../../aspose.email.clients/emailclient/)
* interface [IAsyncSmtpClient](../iasyncsmtpclient/)
* interface [IMailTransferAgent](../imailtransferagent/)
* namespace [Aspose.Email.Clients.Smtp](../../aspose.email.clients.smtp/)
* assembly [Aspose.Email](../../)


