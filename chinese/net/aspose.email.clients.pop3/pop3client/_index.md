---
title: "类 Pop3Client"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Pop3.Pop3Client 类。允许应用程序使用邮局协议版本 3 POP3 访问和操作消息。"
type: docs
weight: 15800
url: /zh/net/aspose.email.clients.pop3/pop3client/
---
## Pop3Client class

允许应用程序使用邮局协议版本 3（POP3）访问和操作消息。

```csharp
public sealed class Pop3Client : EmailClient, IAsyncPop3Client
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Pop3Client](pop3client/#constructor)() | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_1)(string) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_3)(string, int) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_2)(string, SecurityOptions) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_4)(string, int, SecurityOptions) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_11)(string, string, string) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_6)(string, int, string, string) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_12)(string, string, string, SecurityOptions) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_5)(string, int, string, ITokenProvider, SecurityOptions) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_9)(string, int, string, string, RemoteCertificateValidationCallback) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_7)(string, int, string, string, SecurityOptions) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_8)(string, int, string, string, bool, SecurityOptions) | 初始化 `Pop3Client` 类的新实例 |
| [Pop3Client](pop3client/#constructor_10)(string, int, string, string, RemoteCertificateValidationCallback, SecurityOptions) | 初始化 `Pop3Client` 类的新实例 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AccessToken](../../aspose.email.clients/emailclient/accesstoken/) { get; set; } | 获取或设置访问令牌。 |
| [AllowedAuthentication](../../aspose.email.clients.pop3/pop3client/allowedauthentication/) { get; set; } | 获取或设置用户允许的身份验证类型的枚举 |
| virtual [ClientCertificates](../../aspose.email.clients/emailclient/clientcertificates/) { get; } | 包含客户端证书的集合 |
| virtual [ConnectionAsgmtMode](../../aspose.email.clients/emailclient/connectionasgmtmode/) { get; set; } | 获取或设置定义多线程环境中连接分配模式的值。以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。这些连接可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建。如果默认连接未被使用（取决于连接分配模式），则会隐式使用主连接。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。若默认连接未创建或未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法都会隐式使用它。如果未为线程创建默认连接，则在该线程中调用的所有电子邮件客户端方法都会使用主连接。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某线程尚未创建默认连接（首次调用电子邮件客户端方法），电子邮件客户端将在执行首次操作前为该线程隐式创建默认连接。用户不能使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当为线程创建默认连接后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接。 |
| virtual [ConnectionCheckupPeriod](../../aspose.email.clients/emailclient/connectioncheckupperiod/) { get; set; } | 连接检查周期（毫秒）。默认值为 5 分钟。 |
| virtual [ConnectionsQuantity](../../aspose.email.clients/emailclient/connectionsquantity/) { get; set; } | 获取或设置多连接模式下的连接数量 |
| [ConnectionState](../../aspose.email.clients/emailclient/connectionstate/) { get; } | 获取连接的当前状态。 |
| virtual [CurrentConnection](../../aspose.email.clients/emailclient/currentconnection/) { get; } | 根据 ConnectionAsgmtMode 选项获取当前连接。 |
| override [DefaultPort](../../aspose.email.clients.pop3/pop3client/defaultport/) { get; } | 获取客户端的默认端口。 |
| [EnableLogger](../../aspose.email.clients/emailclient/enablelogger/) { get; set; } | 获取或设置允许启用/禁用日志记录器的值。 |
| [GreetingTimeout](../../aspose.email.clients/emailclient/greetingtimeout/) { get; set; } | 获取或设置在建立连接时使用的问候超时。请注意，问候超时不能为无限。电子邮件客户端可能会执行相当长的操作。为了限制操作时间，用户必须使用 [`Timeout`](../../aspose.email.clients/emailclient/timeout/) 属性。该属性的值必须具有较长的间隔，以免阻止长时间操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会耗时很长。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到建立连接。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时触发问候字符串，客户端才会转到下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，从而缩短自动连接建立的时间。 |
| virtual [Host](../../aspose.email.clients/emailclient/host/) { get; set; } | 获取或设置主机名。 |
| [LogFileName](../../aspose.email.clients/emailclient/logfilename/) { get; set; } | 获取或设置日志文件名。 |
| virtual [Password](../../aspose.email.clients/emailclient/password/) { get; set; } | 获取或设置密码。密码限制由服务器实现（即客户端连接的服务器）定义。 |
| virtual [Port](../../aspose.email.clients/emailclient/port/) { get; set; } | 获取或设置端口。 |
| virtual [Proxy](../../aspose.email.clients/emailclient/proxy/) { get; set; } | 获取或设置客户端的代理。 |
| virtual [SecurityOptions](../../aspose.email.clients/emailclient/securityoptions/) { get; set; } | 邮件客户端的安全模式 |
| [SupportedAuthentication](../../aspose.email.clients.pop3/pop3client/supportedauthentication/) { get; } | 获取服务器支持的身份验证类型的枚举。 |
| virtual [SupportedEncryption](../../aspose.email.clients/emailclient/supportedencryption/) { get; set; } | 定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .NET Framework 支持的协议版本。如果某些协议版本未被您当前的 .NET Framework 版本支持，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [`EncryptionProtocols`](../../aspose.email.clients.base/encryptionprotocols/) 文档以获取更多详细信息。如果您想在不进行兼容性检查的情况下设置加密协议，请使用 [`SetSupportedEncryptionUnsafe`](../../aspose.email.clients/emailclient/setsupportedencryptionunsafe/) 方法。默认值为：Tls &#x7C; Tls11 &#x7C; Tls12 &#x7C; Tls13（前提是您当前的 .NET Framework 版本支持这些 TLS 版本）。 |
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
| [CommitDeletes](../../aspose.email.clients.pop3/pop3client/commitdeletes/#commitdeletes)() | 提交删除操作 |
| [CommitDeletes](../../aspose.email.clients.pop3/pop3client/commitdeletes/#commitdeletes_1)(IConnection) | 提交删除操作 |
| [CommitDeletes](../../aspose.email.clients.pop3/pop3client/commitdeletes/#commitdeletes_2)(int) | 提交删除操作 |
| [CommitDeletesAsync](../../aspose.email.clients.pop3/pop3client/commitdeletesasync/#commitdeletesasync)() | 提交删除操作 |
| [CommitDeletesAsync](../../aspose.email.clients.pop3/pop3client/commitdeletesasync/#commitdeletesasync_5)(CancellationToken) | 提交删除操作 |
| [CommitDeletesAsync](../../aspose.email.clients.pop3/pop3client/commitdeletesasync/#commitdeletesasync_1)(IConnection) | 提交删除操作 |
| [CommitDeletesAsync](../../aspose.email.clients.pop3/pop3client/commitdeletesasync/#commitdeletesasync_3)(int) | 提交删除操作 |
| [CommitDeletesAsync](../../aspose.email.clients.pop3/pop3client/commitdeletesasync/#commitdeletesasync_2)(IConnection, CancellationToken) | 提交删除操作 |
| [CommitDeletesAsync](../../aspose.email.clients.pop3/pop3client/commitdeletesasync/#commitdeletesasync_4)(int, CancellationToken) | 提交删除操作 |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/)() | 为未关联线程的操作创建新的独立连接（非默认连接）。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。 |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/)(bool) | 为操作创建新的（默认或独立）连接。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。 |
| [DeleteMessage](../../aspose.email.clients.pop3/pop3client/deletemessage/#deletemessage_2)(int) | 删除消息 |
| [DeleteMessage](../../aspose.email.clients.pop3/pop3client/deletemessage/#deletemessage_3)(string) | 删除消息 |
| [DeleteMessage](../../aspose.email.clients.pop3/pop3client/deletemessage/#deletemessage)(IConnection, int) | 删除消息 |
| [DeleteMessage](../../aspose.email.clients.pop3/pop3client/deletemessage/#deletemessage_1)(IConnection, string) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync_4)(int) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync_6)(string) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync)(IConnection, int) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync_2)(IConnection, string) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync_5)(int, CancellationToken) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync_7)(string, CancellationToken) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync_1)(IConnection, int, CancellationToken) | 删除消息 |
| [DeleteMessageAsync](../../aspose.email.clients.pop3/pop3client/deletemessageasync/#deletemessageasync_3)(IConnection, string, CancellationToken) | 删除消息 |
| [DeleteMessages](../../aspose.email.clients.pop3/pop3client/deletemessages/#deletemessages)() | 删除所有消息 |
| [DeleteMessages](../../aspose.email.clients.pop3/pop3client/deletemessages/#deletemessages_1)(IConnection) | 删除所有消息 |
| [DeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/deletemessagesasync/#deletemessagesasync)() | 删除所有消息 |
| [DeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/deletemessagesasync/#deletemessagesasync_3)(CancellationToken) | 删除所有消息 |
| [DeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/deletemessagesasync/#deletemessagesasync_1)(IConnection) | 删除所有消息 |
| [DeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/deletemessagesasync/#deletemessagesasync_2)(IConnection, CancellationToken) | 删除所有消息 |
| virtual [Dispose](../../aspose.email.clients/emailclient/dispose/)() | 完成与服务器的所有操作。 |
| [FetchMessage](../../aspose.email.clients.pop3/pop3client/fetchmessage/#fetchmessage_2)(int) | 获取消息 |
| [FetchMessage](../../aspose.email.clients.pop3/pop3client/fetchmessage/#fetchmessage_3)(string) | 获取消息 |
| [FetchMessage](../../aspose.email.clients.pop3/pop3client/fetchmessage/#fetchmessage)(IConnection, int) | 获取消息 |
| [FetchMessage](../../aspose.email.clients.pop3/pop3client/fetchmessage/#fetchmessage_1)(IConnection, string) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync_4)(int) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync_6)(string) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync)(IConnection, int) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync_2)(IConnection, string) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync_5)(int, CancellationToken) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync_7)(string, CancellationToken) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync_1)(IConnection, int, CancellationToken) | 获取消息 |
| [FetchMessageAsync](../../aspose.email.clients.pop3/pop3client/fetchmessageasync/#fetchmessageasync_3)(IConnection, string, CancellationToken) | 获取消息 |
| [FetchMessages](../../aspose.email.clients.pop3/pop3client/fetchmessages/#fetchmessages_2)(IEnumerable&lt;int&gt;) | 获取消息 |
| [FetchMessages](../../aspose.email.clients.pop3/pop3client/fetchmessages/#fetchmessages_3)(IEnumerable&lt;string&gt;) | 获取消息 |
| [FetchMessages](../../aspose.email.clients.pop3/pop3client/fetchmessages/#fetchmessages)(IConnection, IEnumerable&lt;int&gt;) | 获取消息 |
| [FetchMessages](../../aspose.email.clients.pop3/pop3client/fetchmessages/#fetchmessages_1)(IConnection, IEnumerable&lt;string&gt;) | 获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync_4)(IEnumerable&lt;int&gt;) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync_6)(IEnumerable&lt;string&gt;) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync)(IConnection, IEnumerable&lt;int&gt;) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync_2)(IConnection, IEnumerable&lt;string&gt;) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync_5)(IEnumerable&lt;int&gt;, CancellationToken) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync_7)(IEnumerable&lt;string&gt;, CancellationToken) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync_1)(IConnection, IEnumerable&lt;int&gt;, CancellationToken) | 异步获取消息 |
| [FetchMessagesAsync](../../aspose.email.clients.pop3/pop3client/fetchmessagesasync/#fetchmessagesasync_3)(IConnection, IEnumerable&lt;string&gt;, CancellationToken) | 异步获取消息 |
| virtual [GetCapabilities](../../aspose.email.clients/emailclient/getcapabilities/)() |  |
| [GetMailboxInfo](../../aspose.email.clients.pop3/pop3client/getmailboxinfo/#getmailboxinfo)() | 获取邮箱状态信息 |
| [GetMailboxInfo](../../aspose.email.clients.pop3/pop3client/getmailboxinfo/#getmailboxinfo_3)(bool) | 获取邮箱状态信息 |
| [GetMailboxInfo](../../aspose.email.clients.pop3/pop3client/getmailboxinfo/#getmailboxinfo_1)(IConnection) | 获取邮箱状态信息 |
| [GetMailboxInfo](../../aspose.email.clients.pop3/pop3client/getmailboxinfo/#getmailboxinfo_2)(IConnection, bool) | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync)() | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync_5)(bool) | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync_7)(CancellationToken) | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync_1)(IConnection) | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync_6)(bool, CancellationToken) | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync_2)(IConnection, bool) | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync_4)(IConnection, CancellationToken) | 获取邮箱状态信息 |
| [GetMailboxInfoAsync](../../aspose.email.clients.pop3/pop3client/getmailboxinfoasync/#getmailboxinfoasync_3)(IConnection, bool, CancellationToken) | 获取邮箱状态信息 |
| [GetMailboxSize](../../aspose.email.clients.pop3/pop3client/getmailboxsize/#getmailboxsize)() | 获取邮箱大小 |
| [GetMailboxSize](../../aspose.email.clients.pop3/pop3client/getmailboxsize/#getmailboxsize_1)(IConnection) | 获取邮箱大小 |
| [GetMailboxSizeAsync](../../aspose.email.clients.pop3/pop3client/getmailboxsizeasync/#getmailboxsizeasync)() | 获取邮箱大小 |
| [GetMailboxSizeAsync](../../aspose.email.clients.pop3/pop3client/getmailboxsizeasync/#getmailboxsizeasync_3)(CancellationToken) | 获取邮箱大小 |
| [GetMailboxSizeAsync](../../aspose.email.clients.pop3/pop3client/getmailboxsizeasync/#getmailboxsizeasync_1)(IConnection) | 获取邮箱大小 |
| [GetMailboxSizeAsync](../../aspose.email.clients.pop3/pop3client/getmailboxsizeasync/#getmailboxsizeasync_2)(IConnection, CancellationToken) | 获取邮箱大小 |
| [GetMessageCount](../../aspose.email.clients.pop3/pop3client/getmessagecount/#getmessagecount)() | 获取消息数量 |
| [GetMessageCount](../../aspose.email.clients.pop3/pop3client/getmessagecount/#getmessagecount_3)(bool) | 获取消息数量 |
| [GetMessageCount](../../aspose.email.clients.pop3/pop3client/getmessagecount/#getmessagecount_1)(IConnection) | 获取消息数量 |
| [GetMessageCount](../../aspose.email.clients.pop3/pop3client/getmessagecount/#getmessagecount_2)(IConnection, bool) | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync)() | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync_5)(bool) | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync_7)(CancellationToken) | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync_1)(IConnection) | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync_6)(bool, CancellationToken) | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync_2)(IConnection, bool) | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync_4)(IConnection, CancellationToken) | 获取消息数量 |
| [GetMessageCountAsync](../../aspose.email.clients.pop3/pop3client/getmessagecountasync/#getmessagecountasync_3)(IConnection, bool, CancellationToken) | 获取消息数量 |
| [GetMessageHeaders](../../aspose.email.clients.pop3/pop3client/getmessageheaders/#getmessageheaders_2)(int) | 获取消息头部 |
| [GetMessageHeaders](../../aspose.email.clients.pop3/pop3client/getmessageheaders/#getmessageheaders_3)(string) | 获取消息头部 |
| [GetMessageHeaders](../../aspose.email.clients.pop3/pop3client/getmessageheaders/#getmessageheaders)(IConnection, int) | 获取消息头部 |
| [GetMessageHeaders](../../aspose.email.clients.pop3/pop3client/getmessageheaders/#getmessageheaders_1)(IConnection, string) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync_4)(int) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync_6)(string) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync)(IConnection, int) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync_2)(IConnection, string) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync_5)(int, CancellationToken) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync_7)(string, CancellationToken) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync_1)(IConnection, int, CancellationToken) | 获取消息头部 |
| [GetMessageHeadersAsync](../../aspose.email.clients.pop3/pop3client/getmessageheadersasync/#getmessageheadersasync_3)(IConnection, string, CancellationToken) | 获取消息头部 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo_4)(int) | 获取该消息的信息 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo_6)(string) | 获取该消息的信息 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo)(IConnection, int) | 获取该消息的信息 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo_2)(IConnection, string) | 获取该消息的信息 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo_5)(int, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo_7)(string, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo_1)(IConnection, int, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfo](../../aspose.email.clients.pop3/pop3client/getmessageinfo/#getmessageinfo_3)(IConnection, string, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_8)(int) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_12)(string) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync)(IConnection, int) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_4)(IConnection, string) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_11)(int, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_9)(int, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_15)(string, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_13)(string, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_3)(IConnection, int, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_1)(IConnection, int, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_7)(IConnection, string, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_5)(IConnection, string, Pop3ListFields) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_10)(int, Pop3ListFields, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_14)(string, Pop3ListFields, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_2)(IConnection, int, Pop3ListFields, CancellationToken) | 获取该消息的信息 |
| [GetMessageInfoAsync](../../aspose.email.clients.pop3/pop3client/getmessageinfoasync/#getmessageinfoasync_6)(IConnection, string, Pop3ListFields, CancellationToken) | 获取该消息的信息 |
| [GetMessageSize](../../aspose.email.clients.pop3/pop3client/getmessagesize/#getmessagesize_2)(int) | 获取消息大小 |
| [GetMessageSize](../../aspose.email.clients.pop3/pop3client/getmessagesize/#getmessagesize_3)(string) | 获取消息大小 |
| [GetMessageSize](../../aspose.email.clients.pop3/pop3client/getmessagesize/#getmessagesize)(IConnection, int) | 获取消息大小 |
| [GetMessageSize](../../aspose.email.clients.pop3/pop3client/getmessagesize/#getmessagesize_1)(IConnection, string) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync_4)(int) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync_6)(string) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync)(IConnection, int) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync_2)(IConnection, string) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync_5)(int, CancellationToken) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync_7)(string, CancellationToken) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync_1)(IConnection, int, CancellationToken) | 获取消息大小 |
| [GetMessageSizeAsync](../../aspose.email.clients.pop3/pop3client/getmessagesizeasync/#getmessagesizeasync_3)(IConnection, string, CancellationToken) | 获取消息大小 |
| [GetMessageUniqueId](../../aspose.email.clients.pop3/pop3client/getmessageuniqueid/#getmessageuniqueid_1)(int) | 获取消息唯一标识 |
| [GetMessageUniqueId](../../aspose.email.clients.pop3/pop3client/getmessageuniqueid/#getmessageuniqueid)(IConnection, int) | 获取消息唯一标识 |
| [GetMessageUniqueIdAsync](../../aspose.email.clients.pop3/pop3client/getmessageuniqueidasync/#getmessageuniqueidasync_2)(int) | 获取消息唯一标识 |
| [GetMessageUniqueIdAsync](../../aspose.email.clients.pop3/pop3client/getmessageuniqueidasync/#getmessageuniqueidasync)(IConnection, int) | 获取消息唯一标识 |
| [GetMessageUniqueIdAsync](../../aspose.email.clients.pop3/pop3client/getmessageuniqueidasync/#getmessageuniqueidasync_3)(int, CancellationToken) | 获取消息唯一标识 |
| [GetMessageUniqueIdAsync](../../aspose.email.clients.pop3/pop3client/getmessageuniqueidasync/#getmessageuniqueidasync_1)(IConnection, int, CancellationToken) | 获取消息唯一标识 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages)() | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_11)(bool) | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_1)(IConnection) | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_12)(IEnumerable&lt;int&gt;) | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_13)(IEnumerable&lt;string&gt;) | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_10)(MailQuery) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_8)(Pop3ListFields) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_5)(IConnection, bool) | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_6)(IConnection, IEnumerable&lt;int&gt;) | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_7)(IConnection, IEnumerable&lt;string&gt;) | 列出消息。获取每条消息的信息 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_4)(IConnection, MailQuery) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_2)(IConnection, Pop3ListFields) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_9)(Pop3ListFields, bool, MailQuery) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.pop3/pop3client/listmessages/#listmessages_3)(IConnection, Pop3ListFields, bool, MailQuery) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync)() | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_17)(bool) | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_19)(CancellationToken) | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_1)(IConnection) | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_15)(MailQuery) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_11)(Pop3ListFields) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_18)(bool, CancellationToken) | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_8)(IConnection, bool) | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_10)(IConnection, CancellationToken) | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_6)(IConnection, MailQuery) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_2)(IConnection, Pop3ListFields) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_16)(MailQuery, CancellationToken) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_14)(Pop3ListFields, CancellationToken) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_9)(IConnection, bool, CancellationToken) | 列出消息。获取每条消息的信息 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_7)(IConnection, MailQuery, CancellationToken) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_5)(IConnection, Pop3ListFields, CancellationToken) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_12)(Pop3ListFields, bool, MailQuery) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_3)(IConnection, Pop3ListFields, bool, MailQuery) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_13)(Pop3ListFields, bool, MailQuery, CancellationToken) | 列出消息。 |
| [ListMessagesAsync](../../aspose.email.clients.pop3/pop3client/listmessagesasync/#listmessagesasync_4)(IConnection, Pop3ListFields, bool, MailQuery, CancellationToken) | 列出消息。 |
| [LoadMessageInfoList](../../aspose.email.clients.pop3/pop3client/loadmessageinfolist/#loadmessageinfolist_3)(IEnumerable&lt;int&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoList](../../aspose.email.clients.pop3/pop3client/loadmessageinfolist/#loadmessageinfolist_2)(IEnumerable&lt;Pop3MessageInfo&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoList](../../aspose.email.clients.pop3/pop3client/loadmessageinfolist/#loadmessageinfolist_1)(IConnection, IEnumerable&lt;int&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoList](../../aspose.email.clients.pop3/pop3client/loadmessageinfolist/#loadmessageinfolist)(IConnection, IEnumerable&lt;Pop3MessageInfo&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_7)(IEnumerable&lt;int&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_5)(IEnumerable&lt;Pop3MessageInfo&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_4)(Pop3LoadMessageInfoList) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_2)(IConnection, IEnumerable&lt;int&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync)(IConnection, IEnumerable&lt;Pop3MessageInfo&gt;) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_8)(IEnumerable&lt;int&gt;, CancellationToken) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_6)(IEnumerable&lt;Pop3MessageInfo&gt;, CancellationToken) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_3)(IConnection, IEnumerable&lt;int&gt;, CancellationToken) | 加载 Pop3MessageInfo 列表 |
| [LoadMessageInfoListAsync](../../aspose.email.clients.pop3/pop3client/loadmessageinfolistasync/#loadmessageinfolistasync_1)(IConnection, IEnumerable&lt;Pop3MessageInfo&gt;, CancellationToken) | 加载 Pop3MessageInfo 列表 |
| override [Noop](../../aspose.email.clients.pop3/pop3client/noop/#noop)() | 'No operation' 命令 |
| override [Noop](../../aspose.email.clients.pop3/pop3client/noop/#noop_1)(IConnection) | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.pop3/pop3client/noopasync/#noopasync)() | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.pop3/pop3client/noopasync/#noopasync_3)(CancellationToken) | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.pop3/pop3client/noopasync/#noopasync_1)(IConnection) | 'No operation' 命令 |
| [NoopAsync](../../aspose.email.clients.pop3/pop3client/noopasync/#noopasync_2)(IConnection, CancellationToken) | 'No operation' 命令 |
| [ResetLogSettings](../../aspose.email.clients/emailclient/resetlogsettings/)() | 将日志设置重置为默认值。 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage_4)(int, Stream) | 获取并将消息保存为流 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage_5)(int, string) | 获取并将消息保存到文件中 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage_6)(string, Stream) | 获取并将消息保存为流 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage_7)(string, string) | 获取并将消息保存到文件中 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage)(IConnection, int, Stream) | 获取并将消息保存为流 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage_1)(IConnection, int, string) | 获取并将消息保存到文件中 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage_2)(IConnection, string, Stream) | 获取并将消息保存为流 |
| [SaveMessage](../../aspose.email.clients.pop3/pop3client/savemessage/#savemessage_3)(IConnection, string, string) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_8)(int, Stream) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_10)(int, string) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_12)(string, Stream) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_14)(string, string) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync)(IConnection, int, Stream) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_2)(IConnection, int, string) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_4)(IConnection, string, Stream) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_6)(IConnection, string, string) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_9)(int, Stream, CancellationToken) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_11)(int, string, CancellationToken) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_13)(string, Stream, CancellationToken) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_15)(string, string, CancellationToken) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_1)(IConnection, int, Stream, CancellationToken) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_3)(IConnection, int, string, CancellationToken) | 获取并将消息保存到文件中 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_5)(IConnection, string, Stream, CancellationToken) | 获取并将消息保存为流 |
| [SaveMessageAsync](../../aspose.email.clients.pop3/pop3client/savemessageasync/#savemessageasync_7)(IConnection, string, string, CancellationToken) | 获取并将消息保存到文件中 |
| [SetSupportedEncryptionUnsafe](../../aspose.email.clients/emailclient/setsupportedencryptionunsafe/)(EncryptionProtocols) | 定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。请使用 [`SupportedEncryption`](../../aspose.email.clients/emailclient/supportedencryption/) 属性来安全地仅设置 .net 框架明确支持的协议。请注意，如果您当前的 .net 框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。 |
| [UndeleteMessages](../../aspose.email.clients.pop3/pop3client/undeletemessages/#undeletemessages)() | 恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| [UndeleteMessages](../../aspose.email.clients.pop3/pop3client/undeletemessages/#undeletemessages_1)(IConnection) | 恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| [UndeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/undeletemessagesasync/#undeletemessagesasync)() | 恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| [UndeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/undeletemessagesasync/#undeletemessagesasync_3)(CancellationToken) | 恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| [UndeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/undeletemessagesasync/#undeletemessagesasync_1)(IConnection) | 恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| [UndeleteMessagesAsync](../../aspose.email.clients.pop3/pop3client/undeletemessagesasync/#undeletemessagesasync_2)(IConnection, CancellationToken) | 恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| override [ValidateCredentials](../../aspose.email.clients.pop3/pop3client/validatecredentials/#validatecredentials)() | 执行凭据验证 |
| [ValidateCredentials](../../aspose.email.clients.pop3/pop3client/validatecredentials/#validatecredentials_1)(IConnection) | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.pop3/pop3client/validatecredentialsasync/#validatecredentialsasync)() | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.pop3/pop3client/validatecredentialsasync/#validatecredentialsasync_3)(CancellationToken) | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.pop3/pop3client/validatecredentialsasync/#validatecredentialsasync_1)(IConnection) | 执行凭据验证 |
| [ValidateCredentialsAsync](../../aspose.email.clients.pop3/pop3client/validatecredentialsasync/#validatecredentialsasync_2)(IConnection, CancellationToken) | 执行凭据验证 |
| static [CreateAsync](../../aspose.email.clients.pop3/pop3client/createasync/)(string, string, IAsyncTokenProvider, int, SecurityOptions, CancellationToken) | 创建 `Pop3Client` 类的新实例 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [BindIPEndPoint](../../aspose.email.clients/emailclient/bindipendpoint/) | 将 Socket 与本地端点关联。 |
| event [OnConnect](../../aspose.email.clients/emailclient/onconnect/) | 当客户端建立连接时，会触发 OnConnect 事件。 |

### 另请参见

* class [EmailClient](../../aspose.email.clients/emailclient/)
* interface [IAsyncPop3Client](../iasyncpop3client/)
* namespace [Aspose.Email.Clients.Pop3](../../aspose.email.clients.pop3/)
* assembly [Aspose.Email](../../)


