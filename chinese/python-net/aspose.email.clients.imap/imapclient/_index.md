---
title: "ImapClient"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 120
url: /zh/python-net/aspose.email.clients.imap/imapclient/
---

## ImapClient class

允许应用程序通过使用互联网消息访问协议 (IMAP) 来访问和操作 <br/>            消息。

ImapClient 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| ImapClient() | 初始化一个新的 [ImapClient](/email/python-net/aspose.email.clients.imap/imapclient/) 类实例 |
| ImapClient(host) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, security_options) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port, security_options) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, username, password) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, username, password, security_options) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port, username, password) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port, username, password, security_options) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, username, auth_info, use_o_auth) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, username, auth_info, use_o_auth, security_options) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port, username, auth_info, use_o_auth) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port, username, auth_info, use_o_auth, security_options) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, username, token_provider) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, username, token_provider, security_options) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port, username, token_provider) | 初始化 ImapClient 类的新实例 |
| ImapClient(host, port, username, token_provider, security_options) | 初始化 ImapClient 类的新实例 |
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
| use_default_credentials | 获取或设置一个布尔值，用于控制是否在请求中发送 DefaultCredentials。<br/> 此选项仅在 NTLM 身份验证时使用！ |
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
| delimiter | 获取或设置文件夹层次结构的分隔符。 |
| auto_commit | 指示是否自动执行提交操作 <br/>            当文件夹更改或在连接关闭前。 |
| support_old_server | 指示在接收消息时是否需要支持旧服务器。 |
| read_only | 获取或设置指示是否允许对邮箱的永久状态（包括每用户状态）进行更改的值。 |
| gm_ext_1_supported | 定义是否支持 Google X-GM-EXT-1 扩展 |
| thread_algorithms | 获取支持的线程算法 |
| thread_supported | 获取有关是否支持 Thread 命令的信息 |
| sort_supported | 获取有关是否支持 Sort 命令的信息 |
| quota_supported | 获取有关是否支持配额的信息 |
| extended_list_supported | 获取有关是否支持 LIST 命令扩展的信息<br/>            See more https://tools.ietf.org/html/rfc5258 |
| special_use_supported | 获取有关是否支持特殊用途邮箱的信息<br/>            See more: https://tools.ietf.org/html/rfc6154 |
| id_supported | 获取有关是否支持 ID 扩展的信息<br/>            See more: https://tools.ietf.org/html/rfc2971 |
| namespace_supported | 获取有关是否支持 NAMESPACE 扩展的信息<br/>            See more: https://tools.ietf.org/html/rfc2342 |
| unselect_supported | 获取有关是否支持 UNSELECT 扩展的信息<br/>            See more: https://tools.ietf.org/html/rfc2342 |
| sasl_ir_supported | 获取有关是否支持 SASL 初始客户端响应扩展的信息<br/>            See more: https://tools.ietf.org/html/rfc4959 |
| move_supported | 获取有关是否支持 MOVE 扩展的信息<br/>            See more: https://tools.ietf.org/html/rfc6851 |
| condstore_supported | 获取有关是否支持 CONDSTORE 扩展的信息<br/>            See more: https://tools.ietf.org/html/rfc7162 |
| qresync_supported | 获取有关是否支持 QRESYNC 扩展的信息<br/>            查看更多: https://tools.ietf.org/html/rfc7162 |
| annotate_supported | 获取有关是否支持 ANNOTATE 扩展的信息<br/>            查看更多: https://tools.ietf.org/html/rfc5257 |
| uid_plus_supported | 获取有关是否支持 UIDPLUS 扩展的信息<br/>            查看更多: https://tools.ietf.org/html/rfc4315 |
| enable_supported | 获取有关是否支持 ENABLE 扩展的信息<br/>            查看更多: https://tools.ietf.org/html/rfc5161 |
| children_supported | 获取有关是否支持 CHILDREN 扩展的信息<br/>            查看更多: https://tools.ietf.org/html/rfc3348 |
| e_search_supported | 获取有关是否支持 ESEARCH 扩展的信息<br/>            查看更多: https://tools.ietf.org/html/rfc4731 |
| compress_supported | 获取有关是否支持 COMPRESS 扩展的信息<br/>            查看更多: https://tools.ietf.org/html/rfc4978 |
| server_supported_compression | 获取服务器支持的压缩类型信息。<br/>            查看更多: https://tools.ietf.org/html/rfc4978 |
| exchange_id_automatically | 获取或设置指示客户端是否应自动向服务器介绍自身信息的值。 <br/>            查看更多: https://tools.ietf.org/html/rfc2971 |
| client_identification_info | 获取或设置客户端标识信息<br/>            查看更多: https://tools.ietf.org/html/rfc2971 |
| server_identification_info | 获取服务器标识信息<br/>            查看更多: https://tools.ietf.org/html/rfc2971 |
| mailbox_info | 获取特殊用途邮箱的集合<br/>            查看更多: http://tools.ietf.org/html/rfc6154 and https://tools.ietf.org/html/rfc8457 |
| default_folder | ImapClients 的默认文件夹 |
| current_folder | 获取当前文件夹 |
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
| add_message_flags(connection, sequence_number, flags) |  |
| add_message_flags(connection, unique_id, flags) |  |
| add_message_flags(sequence_number, flags) |  |
| add_message_flags(unique_id, flags) |  |
| add_message_flags(connection, sequence_number, flags, modification_sequence) |  |
| add_message_flags(connection, unique_id, flags, modification_sequence) |  |
| add_message_flags(sequence_number, flags, modification_sequence) |  |
| add_message_flags(unique_id, flags, modification_sequence) |  |
| add_message_flags(start_uid, end_uid, flags) |  |
| add_message_flags(start_sequence, end_sequence, flags) |  |
| add_message_flags(connection, start_uid, end_uid, flags) |  |
| add_message_flags(connection, start_sequence, end_sequence, flags) |  |
| add_message_flags(start_uid, end_uid, flags, modification_sequence) |  |
| add_message_flags(start_sequence, end_sequence, flags, modification_sequence) |  |
| add_message_flags(connection, start_uid, end_uid, flags, modification_sequence) |  |
| add_message_flags(connection, start_sequence, end_sequence, flags, modification_sequence) |  |
| add_message_flags(uid_set, flags) |  |
| add_message_flags(sequence_set, flags) |  |
| add_message_flags(connection, uid_set, flags) |  |
| add_message_flags(connection, sequence_set, flags) |  |
| add_message_flags(uid_set, flags, modification_sequence) |  |
| add_message_flags(sequence_set, flags, modification_sequence) |  |
| add_message_flags(connection, uid_set, flags, modification_sequence) |  |
| add_message_flags(connection, sequence_set, flags, modification_sequence) |  |
| add_message_flags(message_info_set, flags) |  |
| add_message_flags(connection, message_info_set, flags) |  |
| add_message_flags(message_info_set, flags, modification_sequence) |  |
| add_message_flags(connection, message_info_set, flags, modification_sequence) |  |
| append_message(connection, message) |  |
| append_message(connection, folder_name, message) |  |
| append_message(connection, file_name) |  |
| append_message(connection, folder_name, file_name) |  |
| append_message(message) |  |
| append_message(folder_name, message) |  |
| append_message(file_name) |  |
| append_message(folder_name, file_name) |  |
| append_messages(connection, messages) |  |
| append_messages(connection, folder_name, messages) |  |
| append_messages(messages) |  |
| append_messages(folder_name, messages) |  |
| backup(connection, folders, file_name, options) |  |
| backup(connection, folders, stream, options) |  |
| backup(folders, file_name, options) |  |
| backup(folders, stream, options) |  |
| change_message_flags(unique_id, flags) |  |
| change_message_flags(sequence_number, flags) |  |
| change_message_flags(connection, unique_id, flags) |  |
| change_message_flags(connection, sequence_number, flags) |  |
| change_message_flags(unique_id, flags, modification_sequence) |  |
| change_message_flags(sequence_number, flags, modification_sequence) |  |
| change_message_flags(connection, unique_id, flags, modification_sequence) |  |
| change_message_flags(connection, sequence_number, flags, modification_sequence) |  |
| change_message_flags(start_uid, end_uid, flags) |  |
| change_message_flags(start_sequence, end_sequence, flags) |  |
| change_message_flags(connection, start_uid, end_uid, flags) |  |
| change_message_flags(connection, start_sequence, end_sequence, flags) |  |
| change_message_flags(start_uid, end_uid, flags, modification_sequence) |  |
| change_message_flags(start_sequence, end_sequence, flags, modification_sequence) |  |
| change_message_flags(connection, start_uid, end_uid, flags, modification_sequence) |  |
| change_message_flags(connection, start_sequence, end_sequence, flags, modification_sequence) |  |
| change_message_flags(uid_set, flags) |  |
| change_message_flags(sequence_set, flags) |  |
| change_message_flags(connection, uid_set, flags) |  |
| change_message_flags(connection, sequence_set, flags) |  |
| change_message_flags(uid_set, flags, modification_sequence) |  |
| change_message_flags(sequence_set, flags, modification_sequence) |  |
| change_message_flags(connection, uid_set, flags, modification_sequence) |  |
| change_message_flags(connection, sequence_set, flags, modification_sequence) |  |
| change_message_flags(message_info_set, flags) |  |
| change_message_flags(connection, message_info_set, flags) |  |
| change_message_flags(message_info_set, flags, modification_sequence) |  |
| change_message_flags(connection, message_info_set, flags, modification_sequence) |  |
| client_capabilities(capability_names) |  |
| client_capabilities(connection, capability_names) |  |
| commit_deletes(connection) |  |
| commit_deletes(connection, sleep) |  |
| commit_deletes() |  |
| commit_deletes(sleep) |  |
| commit_deletes(uid_set) |  |
| commit_deletes(unique_id) |  |
| commit_deletes(start_uid, end_uid) |  |
| commit_deletes(connection, uid_set) |  |
| commit_deletes(connection, unique_id) |  |
| commit_deletes(connection, start_uid, end_uid) |  |
| copy_message(connection, sequence_number, folder_name) |  |
| copy_message(connection, unique_id, folder_name) |  |
| copy_message(sequence_number, folder_name) |  |
| copy_message(unique_id, folder_name) |  |
| copy_messages(connection, start_sequence, end_sequence, folder_name) |  |
| copy_messages(start_sequence, end_sequence, folder_name) |  |
| copy_messages(connection, start_uid, end_uid, folder_name) |  |
| copy_messages(start_uid, end_uid, folder_name) |  |
| copy_messages(sequence_set, folder_name, commit_deletions) |  |
| copy_messages(connection, sequence_set, folder_name) |  |
| copy_messages(sequence_set, folder_name) |  |
| copy_messages(connection, uid_set, folder_name) |  |
| copy_messages(uid_set, folder_name) |  |
| copy_messages(connection, message_info_set, folder_name) |  |
| copy_messages(message_info_set, folder_name) |  |
| create_folder(connection, folder_name) |  |
| 创建文件夹(folder_name) |  |
| delete_folder(connection, folder_name) |  |
| 删除文件夹(folder_name) |  |
| delete_message(connection, sequence_number) |  |
| delete_message(connection, unique_id) |  |
| delete_message(sequence_number) |  |
| delete_message(unique_id) |  |
| 删除消息(connection, sequence_number, modification_sequence) |  |
| 删除消息(connection, unique_id, modification_sequence) |  |
| 删除消息(sequence_number, modification_sequence) |  |
| 删除消息(unique_id, modification_sequence) |  |
| 删除消息(unique_id, commit_now) |  |
| 删除消息(connection, unique_id, commit_now) |  |
| 删除消息(unique_id, modification_sequence, commit_now) |  |
| 删除消息(connection, unique_id, modification_sequence, commit_now) |  |
| 删除多条消息(connection, sequence_set) |  |
| 删除多条消息(connection, uid_set) |  |
| 删除多条消息(sequence_set) |  |
| 删除多条消息(uid_set) |  |
| 删除多条消息(connection, sequence_set, modification_sequence) |  |
| 删除多条消息(connection, uid_set, modification_sequence) |  |
| 删除多条消息(sequence_set, modification_sequence) |  |
| 删除多条消息(uid_set, modification_sequence) |  |
| 删除多条消息(uid_set, commit_now) |  |
| 删除多条消息(connection, uid_set, commit_now) |  |
| 删除多条消息(uid_set, modification_sequence, commit_now) |  |
| 删除多条消息(connection, uid_set, modification_sequence, commit_now) |  |
| 删除多条消息(connection, start_sequence, end_sequence) |  |
| 删除多条消息(connection, start_uid, end_uid) |  |
| 删除多条消息(start_sequence, end_sequence) |  |
| 删除多条消息(start_uid, end_uid) |  |
| 删除消息(connection, start_sequence, end_sequence, modification_sequence) |  |
| 删除消息(connection, start_uid, end_uid, modification_sequence) |  |
| 删除消息(start_sequence, end_sequence, modification_sequence) |  |
| 删除消息(start_uid, end_uid, modification_sequence) |  |
| 删除消息(start_uid, end_uid, commit_now) |  |
| 删除消息(connection, start_uid, end_uid, commit_now) |  |
| 删除消息(start_uid, end_uid, modification_sequence, commit_now) |  |
| 删除消息(connection, start_uid, end_uid, modification_sequence, commit_now) |  |
| 删除消息(connection, message_info_set) |  |
| 删除消息(message_info_set) |  |
| 删除消息(connection, message_info_set, modification_sequence) |  |
| 删除消息(message_info_set, modification_sequence) |  |
| 删除消息(message_info_set, commit_now) |  |
| 删除消息(connection, message_info_set, commit_now) |  |
| 删除消息(message_info_set, modification_sequence, commit_now) |  |
| 删除消息(connection, message_info_set, modification_sequence, commit_now) |  |
| 检查文件夹是否存在(folder_name) |  |
| 检查文件夹是否存在(folder_name, folder_info) |  |
| 检查文件夹是否存在(connection, folder_name) |  |
| 检查文件夹是否存在(connection, folder_name, folder_info) |  |
| 获取附件(connection, sequence_number, attachment_name) |  |
| 获取附件(sequence_number, attachment_name) |  |
| fetch_message(connection, sequence_number) |  |
| 获取消息(connection, sequence_number, ignore_attachment) |  |
| fetch_message(sequence_number) |  |
| 获取消息(sequence_number, ignore_attachment) |  |
| fetch_message(connection, unique_id) |  |
| fetch_message(unique_id) |  |
| fetch_messages(sequence_numbers) |  |
| fetch_messages(uids) |  |
| fetch_messages(connection, sequence_numbers) |  |
| fetch_messages(connection, uids) |  |
| 获取文件夹信息(connection, folder_name) |  |
| get_folder_info(folder_name) |  |
| get_message_threads(conditions) |  |
| get_message_threads(connection, conditions) |  |
| get_namespaces() |  |
| get_namespaces(connection) |  |
| get_quota(connection, quota_root_name) |  |
| get_quota(quota_root_name) |  |
| get_quota_root(connection, mailbox_name) |  |
| get_quota_root(mailbox_name) |  |
| stop_monitoring(folder_name) |  |
| stop_monitoring() |  |
| introduce_client() |  |
| introduce_client(connection) |  |
| introduce_client(client_identification_info) |  |
| introduce_client(connection, client_identification_info) |  |
| list_folders(connection) |  |
| list_folders(connection, parent_folder) |  |
| list_folders(connection, load_full_info) |  |
| 列出文件夹() |  |
| list_folders(parent_folder) |  |
| list_folders(load_full_info) |  |
| list_folders(parent_folder, load_full_info) |  |
| list_folders(connection, parent_folder, load_full_info) |  |
| list_folders(parent_folder, load_full_info, options, return_options) |  |
| list_folders(connection, parent_folder, load_full_info, options, return_options) |  |
| list_message(connection, sequence_number, message_extra_fields) |  |
| 列出消息(connection, sequence_number) |  |
| 列出消息(sequence_number, message_extra_fields) |  |
| 列出消息(sequence_number) |  |
| 列出消息(connection, unique_id, message_extra_fields) |  |
| 列出消息(connection, unique_id) |  |
| 列出消息(unique_id) |  |
| 列出消息(unique_id, message_extra_fields) |  |
| 列出消息(folder_name, fields_list, max_number_of_messages) |  |
| 列出消息(connection, folder_name, fields_list, max_number_of_messages) |  |
| 列出消息(folder_name, unique_id_lst) |  |
| 列出消息(folder_name, sequence_number_lst) |  |
| 列出消息(connection, folder_name, unique_id_lst) |  |
| 列出消息(connection, folder_name, sequence_number_lst) |  |
| 列出消息(connection, folder_name, modification_sequence, retrieve_recursively, message_extra_fields) |  |
| list_messages(connection) |  |
| 列出消息(connection, folder_name) |  |
| 列出消息(connection, retrieve_recursively) |  |
| 列出消息(connection, modification_sequence) |  |
| 列出消息(connection, folder_name, retrieve_recursively) |  |
| list_messages() |  |
| 列出消息(message_extra_fields) |  |
| 列出消息(retrieve_recursively) |  |
| 列出消息(folder_name) |  |
| 列出消息(folder_name, retrieve_recursively) |  |
| 列出消息(folder_name, retrieve_recursively, message_extra_fields) |  |
| 列出消息(modification_sequence) |  |
| 列出消息(connection, folder_name, query, max_number_of_messages) |  |
| list_messages(connection, query) |  |
| list_messages(connection, query, max_number_of_messages) |  |
| list_messages(query) |  |
| list_messages(folder_name, query, max_number_of_messages) |  |
| list_messages(query, max_number_of_messages) |  |
| list_messages(connection, max_number_of_messages) |  |
| list_messages(max_number_of_messages) |  |
| list_messages_by_page(items_per_page, settings) |  |
| list_messages_by_page(items_per_page, page_offset, settings) |  |
| list_messages_by_page(page_info, settings) |  |
| list_messages_by_page(query, page_info, settings) |  |
| move_folder(new_parent_folder, folder_name) |  |
| move_folder(connection, new_parent_folder, folder_name) |  |
| move_message(connection, sequence_number, folder_name, commit_deletions) |  |
| move_message(connection, unique_id, folder_name, commit_deletions) |  |
| move_message(sequence_number, folder_name, commit_deletions) |  |
| move_message(unique_id, folder_name, commit_deletions) |  |
| move_message(connection, sequence_number, folder_name) |  |
| move_message(connection, unique_id, folder_name) |  |
| move_message(sequence_number, folder_name) |  |
| move_message(unique_id, folder_name) |  |
| move_messages(connection, start_sequence, end_sequence, folder_name, commit_deletions) |  |
| move_messages(start_sequence, end_sequence, folder_name, commit_deletions) |  |
| move_messages(connection, start_sequence, end_sequence, folder_name) |  |
| move_messages(start_sequence, end_sequence, folder_name) |  |
| move_messages(connection, sequence_set, folder_name, commit_deletions) |  |
| move_messages(sequence_set, folder_name, commit_deletions) |  |
| move_messages(connection, sequence_set, folder_name) |  |
| move_messages(sequence_set, folder_name) |  |
| move_messages(connection, start_uid, end_uid, folder_name, commit_deletions) |  |
| move_messages(start_uid, end_uid, folder_name, commit_deletions) |  |
| move_messages(connection, start_uid, end_uid, folder_name) |  |
| move_messages(start_uid, end_uid, folder_name) |  |
| move_messages(connection, uid_set, folder_name, commit_deletions) |  |
| move_messages(uid_set, folder_name, commit_deletions) |  |
| move_messages(connection, uid_set, folder_name) |  |
| move_messages(uid_set, folder_name) |  |
| move_messages(connection, message_info_set, folder_name, commit_deletions) |  |
| move_messages(message_info_set, folder_name, commit_deletions) |  |
| move_messages(connection, message_info_set, folder_name) |  |
| move_messages(message_info_set, folder_name) |  |
| remove_message_flags(connection, sequence_number, flags) |  |
| remove_message_flags(connection, unique_id, flags) |  |
| remove_message_flags(sequence_number, flags) |  |
| remove_message_flags(unique_id, flags) |  |
| remove_message_flags(connection, sequence_number, flags, modification_sequence) |  |
| remove_message_flags(connection, unique_id, flags, modification_sequence) |  |
| remove_message_flags(sequence_number, flags, modification_sequence) |  |
| remove_message_flags(unique_id, flags, modification_sequence) |  |
| remove_message_flags(start_uid, end_uid, flags) |  |
| remove_message_flags(start_sequence, end_sequence, flags) |  |
| remove_message_flags(connection, start_uid, end_uid, flags) |  |
| remove_message_flags(connection, start_sequence, end_sequence, flags) |  |
| remove_message_flags(start_uid, end_uid, flags, modification_sequence) |  |
| remove_message_flags(start_sequence, end_sequence, flags, modification_sequence) |  |
| remove_message_flags(connection, start_uid, end_uid, flags, modification_sequence) |  |
| remove_message_flags(connection, start_sequence, end_sequence, flags, modification_sequence) |  |
| remove_message_flags(uid_set, flags) |  |
| remove_message_flags(sequence_set, flags) |  |
| remove_message_flags(connection, uid_set, flags) |  |
| remove_message_flags(connection, sequence_set, flags) |  |
| remove_message_flags(uid_set, flags, modification_sequence) |  |
| remove_message_flags(sequence_set, flags, modification_sequence) |  |
| remove_message_flags(connection, uid_set, flags, modification_sequence) |  |
| remove_message_flags(connection, sequence_set, flags, modification_sequence) |  |
| remove_message_flags(message_info_set, flags) |  |
| remove_message_flags(connection, message_info_set, flags) |  |
| remove_message_flags(message_info_set, flags, modification_sequence) |  |
| remove_message_flags(connection, message_info_set, flags, modification_sequence) |  |
| rename_folder(connection, folder_name, new_folder_name) |  |
| rename_folder(folder_name, new_folder_name) |  |
| request_checkpoint(connection) |  |
| request_checkpoint() |  |
| save_message(connection, sequence_number, result_stream) |  |
| save_message(connection, unique_id, result_stream) |  |
| save_message(connection, unique_id, file_name) |  |
| save_message(connection, sequence_number, file_name) |  |
| save_message(sequence_number, result_stream) |  |
| save_message(unique_id, result_stream) |  |
| save_message(unique_id, file_name) |  |
| save_message(sequence_number, file_name) |  |
| select_folder(connection, folder_name) |  |
| select_folder(connection, folder_name, read_only) |  |
| select_folder(folder_name) |  |
| select_folder(folder_name, read_only) |  |
| set_quota(connection, quota_root_name, resource_name, resource_limit) |  |
| set_quota(quota_root_name, resource_name, resource_limit) |  |
| sort_message_threads(conditions) |  |
| sort_message_threads(connection, conditions) |  |
| subscribe_folder(connection, folder_name) |  |
| subscribe_folder(folder_name) |  |
| undelete_message(connection, sequence_number) |  |
| undelete_message(connection, unique_id) |  |
| undelete_message(sequence_number) |  |
| undelete_message(unique_id) |  |
| undelete_message(connection, sequence_number, modification_sequence) |  |
| undelete_message(connection, unique_id, modification_sequence) |  |
| undelete_message(sequence_number, modification_sequence) |  |
| undelete_message(unique_id, modification_sequence) |  |
| unselect_folder(connection) |  |
| unselect_folder() |  |
| unselect_folder(connection, do_not_expunge) |  |
| unselect_folder(do_not_expunge) |  |
| unsubscribe_folder(connection, folder_name) |  |
| unsubscribe_folder(folder_name) |  |
| reset_log_settings() |  |
| set_supported_encryption_unsafe(value) |  |
| get_capabilities() |  |
| list_attachments(sequence_number) |  |
| restore(pst, settings) |  |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

