---
title: "类 EmailClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.EmailClient 类。表示使用主机凭据创建服务器连接的客户端"
type: docs
weight: 1620
url: /zh/net/aspose.email.clients/emailclient/
---
## EmailClient class

表示使用主机凭证创建服务器连接的客户端。

```csharp
public abstract class EmailClient : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AccessToken](../../aspose.email.clients/emailclient/accesstoken/) { get; set; } | 获取或设置访问令牌。 |
| virtual [ClientCertificates](../../aspose.email.clients/emailclient/clientcertificates/) { get; } | 包含客户端证书的集合 |
| virtual [ConnectionAsgmtMode](../../aspose.email.clients/emailclient/connectionasgmtmode/) { get; set; } | 获取或设置定义多线程环境中连接分配模式的值。以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。这些连接可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建。如果默认连接未被使用（取决于连接分配模式），则会隐式使用主连接。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。若默认连接未创建或未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法都会隐式使用它。如果未为线程创建默认连接，则在该线程中调用的所有电子邮件客户端方法都会使用主连接。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某线程尚未创建默认连接（首次调用电子邮件客户端方法），电子邮件客户端将在执行首次操作前为该线程隐式创建默认连接。用户不能使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当为线程创建默认连接后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接。 |
| virtual [ConnectionCheckupPeriod](../../aspose.email.clients/emailclient/connectioncheckupperiod/) { get; set; } | 连接检查周期（毫秒）。默认值为 5 分钟。 |
| virtual [ConnectionsQuantity](../../aspose.email.clients/emailclient/connectionsquantity/) { get; set; } | 获取或设置多连接模式下的连接数量 |
| [ConnectionState](../../aspose.email.clients/emailclient/connectionstate/) { get; } | 获取连接的当前状态。 |
| virtual [CurrentConnection](../../aspose.email.clients/emailclient/currentconnection/) { get; } | 根据 ConnectionAsgmtMode 选项获取当前连接。 |
| virtual [DefaultPort](../../aspose.email.clients/emailclient/defaultport/) { get; } | 获取客户端的默认端口。 |
| [EnableLogger](../../aspose.email.clients/emailclient/enablelogger/) { get; set; } | 获取或设置允许启用/禁用日志记录器的值。 |
| [GreetingTimeout](../../aspose.email.clients/emailclient/greetingtimeout/) { get; set; } | 获取或设置在建立连接时使用的问候超时。请注意，问候超时不能为无限。邮件客户端可能会执行相当长的操作。为了限制操作时间，用户必须使用 [`Timeout`](./timeout/) 属性。此属性的值必须具有较长的间隔，以免阻止长时间操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会花费很长时间。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，邮件客户端会遍历所有可能的连接参数，直到连接成功。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时达到问候字符串，客户端才会尝试下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，从而缩短自动连接建立的时间。 |
| virtual [Host](../../aspose.email.clients/emailclient/host/) { get; set; } | 获取或设置主机名。 |
| [LogFileName](../../aspose.email.clients/emailclient/logfilename/) { get; set; } | 获取或设置日志文件名。 |
| virtual [Password](../../aspose.email.clients/emailclient/password/) { get; set; } | 获取或设置密码。密码限制由服务器实现（即客户端连接的服务器）定义。 |
| virtual [Port](../../aspose.email.clients/emailclient/port/) { get; set; } | 获取或设置端口。 |
| virtual [Proxy](../../aspose.email.clients/emailclient/proxy/) { get; set; } | 获取或设置客户端的代理。 |
| virtual [SecurityOptions](../../aspose.email.clients/emailclient/securityoptions/) { get; set; } | 邮件客户端的安全模式 |
| virtual [SupportedEncryption](../../aspose.email.clients/emailclient/supportedencryption/) { get; set; } | 定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果您当前的 .NET 框架版本不支持某些协议版本，它们将被忽略和跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [`EncryptionProtocols`](../../aspose.email.clients.base/encryptionprotocols/) 文档以获取更多详细信息。如果您想在不进行兼容性检查的情况下设置加密协议，请使用 [`SetSupportedEncryptionUnsafe`](./setsupportedencryptionunsafe/) 方法。默认值为：Tls &#x7C; Tls11 &#x7C; Tls12 &#x7C; Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本） |
| [Timeout](../../aspose.email.clients/emailclient/timeout/) { get; set; } | 获取或设置邮件操作的超时时间。 |
| [TokenProvider](../../aspose.email.clients/emailclient/tokenprovider/) { get; set; } | 获取或设置允许检索访问令牌的 TokenProvider。 |
| virtual [UseAuthentication](../../aspose.email.clients/emailclient/useauthentication/) { get; set; } | 指示是否使用身份验证。 |
| [UseDateInLogFileName](../../aspose.email.clients/emailclient/usedateinlogfilename/) { get; set; } | 获取或设置指示是否在日志文件名中使用日期的值。 |
| virtual [UseDefaultCredentials](../../aspose.email.clients/emailclient/usedefaultcredentials/) { get; set; } | 获取或设置一个布尔值，用于控制是否在请求中发送 DefaultCredentials。此选项仅用于 NTLM 身份验证！ |
| virtual [UseMultiConnection](../../aspose.email.clients/emailclient/usemulticonnection/) { get; set; } | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。请注意，使用此模式不一定会提升性能。 |
| virtual [UsePipelining](../../aspose.email.clients/emailclient/usepipelining/) { get; set; } | 获取或设置指示是否启用流水线模式的对象。 |
| virtual [Username](../../aspose.email.clients/emailclient/username/) { get; set; } | 获取或设置用户名。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/#createconnection)() | 为未关联线程的操作创建新的独立连接（非默认连接）。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。 |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/#createconnection_1)(bool) | 为操作创建新的（默认或独立）连接。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。 |
| virtual [Dispose](../../aspose.email.clients/emailclient/dispose/)() | 完成与服务器的所有操作。 |
| virtual [GetCapabilities](../../aspose.email.clients/emailclient/getcapabilities/)() |  |
| abstract [Noop](../../aspose.email.clients/emailclient/noop/#noop)() | 'No operation' 命令 |
| abstract [Noop](../../aspose.email.clients/emailclient/noop/#noop_1)(IConnection) | 'No operation' 命令 |
| [ResetLogSettings](../../aspose.email.clients/emailclient/resetlogsettings/)() | 将日志设置重置为默认值。 |
| [SetSupportedEncryptionUnsafe](../../aspose.email.clients/emailclient/setsupportedencryptionunsafe/)(EncryptionProtocols) | 定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。使用 [`SupportedEncryption`](./supportedencryption/) 属性可安全地仅设置 .net 框架明确支持的协议。请注意，如果您当前的 .net 框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。 |
| abstract [ValidateCredentials](../../aspose.email.clients/emailclient/validatecredentials/)() | 检查凭据是否有效 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [BindIPEndPoint](../../aspose.email.clients/emailclient/bindipendpoint/) | 将 Socket 与本地端点关联。 |
| event [OnConnect](../../aspose.email.clients/emailclient/onconnect/) | 当客户端建立连接时，会触发 OnConnect 事件。 |

### 另请参见

* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


