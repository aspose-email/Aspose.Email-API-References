---
title: "SmtpClient"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 60
url: /zh/python-net/aspose.email.clients.smtp/smtpclient/
---

## SmtpClient class

允许应用程序使用简单邮件传输协议 (SMTP) 发送消息。

SmtpClient 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| SmtpClient() | 初始化 [SmtpClient](/email/python-net/aspose.email.clients.smtp/smtpclient/) 类的新实例。 |
| SmtpClient(host) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, security_options) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port, security_options) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, username, password) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, username, password, security_options) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port, username, password) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port, username, password, security_options) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, username, auth_info, use_o_auth) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, username, auth_info, use_o_auth, security_options) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port, username, auth_info, use_o_auth) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port, username, auth_info, use_o_auth, security_options) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, username, token_provider) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, username, token_provider, security_options) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port, username, token_provider) | 初始化 SmtpClient 类的新实例 |
| SmtpClient(host, port, username, token_provider, security_options) | 初始化 SmtpClient 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| enable_logger | 获取或设置允许启用/禁用 logger 的值 |
| log_file_name | 获取或设置日志文件名 |
| use_date_in_log_file_name | 获取或设置指示是否需要在日志文件名中使用日期的值 |
| supported_encryption | 定义要使用的 SSL/TLS 加密协议版本。<br/>            请注意，您只能设置 .net 框架支持的协议版本。<br/>            如果某些协议版本不受您当前 .NET 框架版本支持，它们将被忽略和跳过。<br/>            这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！<br/>            请参阅 [EncryptionProtocols](/email/python-net/aspose.email.clients.base/encryptionprotocols/) 文档以获取更多详细信息。<br/>            请使用 |
| use_pipelining | 获取或设置指示是否启用 pipelining 模式的对象 |
| host | 获取或设置主机名 |
| default_port | 获取客户端的默认端口 |
| port | 获取或设置端口。 |
| security_options | 邮件客户端的安全模式 |
| use_authentication | 指示是否使用身份验证。 |
| connection_checkup_period | 以毫秒为单位的连接检查周期。<br/>            默认值为 5 分钟。 |
| use_default_credentials | 获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。 |
| proxy | 获取或设置客户端的代理。 |
| timeout | 获取或设置邮件操作的超时时间。 |
| greeting_timeout | 获取或设置在建立连接时使用的问候超时时间。<br/>            请注意，问候超时时间不能为无限。<br/>            <br/>            电子邮件客户端可能会执行相当长的操作。为了限制操作时间，用户必须使用 [timeout](/email/python-net/aspose.email.clients/emailclient/) 属性。 <br/>            此属性的取值必须具有较长的间隔，以免阻止长时间操作。 <br/>            但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会花费很长时间。 <br/>            例如，邮件客户端可能使用自动模式来建立连接。 <br/>            在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到建立连接。 <br/>            SMTP、IMAP 和 POP3 服务器在正确建立连接的情况下会向客户端发送问候字符串。 <br/>            服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。 <br/>            如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立 <br/>            非安全或显式 SSL 连接），服务器将不会发送问候字符串。 <br/>            在这种情况下，用户将等待很长时间，直至超时达到问候字符串，客户端才会转到下一个连接选项。 <br/>            为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间， <br/>            并缩短自动建立连接的时间。 |
| password | 获取或设置密码。<br/>            密码限制由服务器实现定义，客户端连接的服务器决定。 |
| access_token | 获取或设置访问令牌。 |
| token_provider | 获取或设置 TokenProvider，以检索访问令牌。 |
| username | 获取或设置用户名。 |
| connection_state | 获取连接的当前状态。 |
| current_connection | 根据 ConnectionAsgmtMode 选项获取当前连接。 |
| connection_asgmt_mode | 获取或设置在多线程环境中定义连接分配模式的值<br/>            <br/>            以下是连接类型：<br/>            <br/>            - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。<br/>            <br/>            - 默认连接是某个线程的默认连接。<br/>              如果默认连接存在且 ConnectionAsgmtMode 允许，则在该线程中执行的邮件客户端的所有方法将隐式使用此连接。<br/>              每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。 <br/>              可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建这些连接。<br/>              如果未使用默认连接（取决于连接分配模式），则会隐式使用主连接代替它。<br/>              <br/>            - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。 <br/>              可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建这些连接。<br/>            <br/>            以下是连接分配类型：<br/>            <br/>            - ConnectionAsgmtType.UseMainOrDefault<br/>            <br/>            此模式是电子邮件客户端的默认使用模式。<br/>            如果未创建默认连接，或未显式将连接作为方法参数传递，电子邮件客户端将在多线程的所有操作中使用主连接。 <br/>            主连接是在与电子邮件客户端同一时间创建的连接。<br/>            用户可以使用 CreateConnection 方法为线程创建默认连接。 <br/>            如果为线程创建了默认连接，则在该线程中调用的电子邮件客户端的所有方法都会隐式使用它。<br/>            如果未为线程创建默认连接，则在该线程中调用的电子邮件客户端的所有方法将使用主连接。<br/>            用户还可以使用 CreateConnection 方法创建未与线程关联的连接（非默认连接）。 <br/>            如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为所调用方法的参数传递。<br/>            用户还可以创建任意数量的连接。每个线程只能有一个默认连接。<br/>            请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。 <br/>            如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。<br/>            为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接（如果使用了它）。<br/>            <br/>            - ConnectionAsgmtType.UseMain<br/>            <br/>            电子邮件客户端在多线程的所有操作中使用主连接。 <br/>            主连接是在与电子邮件客户端同一时间创建的连接。<br/>            用户不能创建默认连接。<br/>            用户可以使用 CreateConnection 方法创建未与线程关联的连接（非默认连接）。 <br/>            如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为所调用方法的参数传递。<br/>            用户还可以创建任意数量的连接。 <br/>            <br/>            - ConnectionAsgmtType.UseDefault<br/>            <br/>            电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。<br/>            如果某个线程尚未创建默认连接（首次调用电子邮件客户端方法时）， <br/>            电子邮件客户端将在执行首次操作之前为该线程隐式创建默认连接。<br/>            用户不能使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。 <br/>            当为线程创建默认连接后，它会隐式用于该线程中调用的电子邮件客户端的所有方法。<br/>            用户还可以使用 CreateConnection 方法创建未与线程关联的连接（非默认连接）。 <br/>            如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为所调用方法的参数传递。<br/>            用户还可以创建任意数量的连接。每个线程只能有一个默认连接。<br/>            请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。 <br/>            如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。<br/>            为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接。 |
| use_multi_connection | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。<br/>            请注意，使用此模式不一定会提升性能。 |
| connections_quantity | 获取或设置多连接模式下的连接数量 |
| hello_message | 获取或设置 HELO/EHLO 字符串。 |
| delivery_method | 获取或设置投递方式。 |
| pickup_directory_location | 获取或设置应用程序保存邮件以供本地 SMTP 服务器处理的目录。<br/>            请注意：仅允许使用绝对路径。 |
| smtp_queue_location | 获取或设置应用程序保存邮件以在 SMTP 队列中发送处理的目录。<br/>            请注意：仅允许使用绝对路径。 |
| use_tnef | 获取或设置一个布尔值，以控制是否以 TNEF 格式发送消息。<br/>            注意，当加载的消息包含 tnef 时，消息将以 TNEF 格式发送。 |
| allowed_authentication | 获取或设置用户允许的身份验证类型的枚举 |
| supported_authentication | 获取服务器支持的身份验证类型的枚举 |
## 方法
| 名称 | 描述 |
| :- | :- |
| noop(connection) |  |
| noop() |  |
| validate_credentials(connection) |  |
| validate_credentials() |  |
| create_connection() |  |
| create_connection(create_as_default_connection) |  |
| forward(connection, sender, recipient, message) |  |
| forward(connection, sender, recipients, message) |  |
| forward(sender, recipient, message) |  |
| forward(sender, recipients, message) |  |
| forward(connection, sender, recipients, message_stream) |  |
| forward(sender, recipients, message_stream) |  |
| send(from_address, recipients, subject, body) |  |
| send(message) |  |
| send(messages) |  |
| send(messages) |  |
| send(messages) |  |
| send(connection, from_address, recipients, subject, body) |  |
| send(connection, message) |  |
| send(connection, messages) |  |
| send(connection, messages) |  |
| send(connection, messages) |  |
| reset_log_settings() |  |
| set_supported_encryption_unsafe(value) |  |
| get_capabilities() |  |
| send_to_queue(messages) |  |

### 另请参阅

* namespace [aspose.email.clients.smtp](/email/python-net/aspose.email.clients.smtp/)
* assembly [Aspose.Email](/email/python-net/)

