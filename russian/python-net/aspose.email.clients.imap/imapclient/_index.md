---
title: "ImapClient"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 120
url: /ru/python-net/aspose.email.clients.imap/imapclient/
---

## ImapClient class

Позволяет приложениям получать доступ к сообщениям и изменять их <br/>            с использованием протокола Internet Message Access Protocol (IMAP).

Тип ImapClient раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| ImapClient() | Инициализирует новый экземпляр класса [ImapClient](/email/python-net/aspose.email.clients.imap/imapclient/). |
| ImapClient(host) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, security_options) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port, security_options) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, username, password) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, username, password, security_options) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port, username, password) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port, username, password, security_options) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, username, auth_info, use_o_auth) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, username, auth_info, use_o_auth, security_options) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port, username, auth_info, use_o_auth) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port, username, auth_info, use_o_auth, security_options) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, username, token_provider) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, username, token_provider, security_options) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port, username, token_provider) | Инициализирует новый экземпляр класса ImapClient |
| ImapClient(host, port, username, token_provider, security_options) | Инициализирует новый экземпляр класса ImapClient |
## Свойства
| Имя | Описание |
| :- | :- |
| enable_logger | Получает или задает значение, позволяющее включать/выключать журнал |
| log_file_name | Получает или задает имя файла журнала |
| use_date_in_log_file_name | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| supported_encryption | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться.<br/>            ПОЖАЛУЙСТА, ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .net framework.<br/>            ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ .NET FRAMEWORK, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ.<br/>            ЭТО МОЖЕТ ПРИВЕСТИ К ПОНИЖЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!!<br/>            Пожалуйста, см. документацию [EncryptionProtocols](/email/python-net/aspose.email.clients.base/encryptionprotocols/) для получения более подробной информации.<br/>            Пожалуйста, используйте |
| use_pipelining | Получает или задает объект, указывающий, включен ли режим конвейеризации. |
| host | Получает или задает имя хоста. |
| default_port | Получает порт по умолчанию для клиента |
| port | Получает или задает порт. |
| security_options | Режим безопасности для почтового клиента |
| use_authentication | Указывает, используется ли аутентификация. |
| connection_checkup_period | Период проверки соединения в миллисекундах.<br/>            Значение по умолчанию — 5 мин. |
| use_default_credentials | Получает или задает логическое значение, которое определяет, отправляются ли DefaultCredentials с запросами.<br/>            Эта опция используется только с аутентификацией NTLM! |
| proxy | Получает или задает прокси для клиента |
| timeout | Получает или задает тайм-аут для почтовых операций |
| greeting_timeout | Получает или задает тайм-аут приветствия, используемый при установлении соединения.<br/>            Обратите внимание, тайм-аут приветствия не может быть бесконечным.<br/>            <br/>            Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователям необходимо использовать свойство [timeout](/email/python-net/aspose.email.clients/emailclient/). <br/>            Значения этого свойства должны иметь длительные интервалы, чтобы не препятствовать длительным операциям. <br/>            Однако в некоторых случаях, если EmailClient использует только свойство Timeout, установление соединения может занять продолжительное время. <br/>            Например, почтовый клиент может использовать автоматический режим установления соединения. <br/>            В этом режиме клиент проходит все возможные параметры соединения, пока соединение не будет установлено. <br/>            Серверы SMTP, IMAP и POP3 при корректном установлении соединения отправляют клиенту строку приветствия. <br/>            Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. <br/>            Если режим соединения не совпадает (например, сервер ожидает неявного SSL соединения, а клиент пытается установить <br/>            незащищённое или явное SSL соединение), сервер не отправит строку приветствия. <br/>            В этом случае пользователь будет ждать длительное время, пока тайм-аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. <br/>            Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм-аут для строки приветствия, <br/>            и сократить время автоматического установления соединения. |
| password | Получает или задает пароль.<br/>            Ограничения пароля определяются реализацией сервера, к которому подключается клиент. |
| access_token | Получает или задает токен доступа. |
| token_provider | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| username | Получает или задает имя пользователя. |
| connection_state | Получает текущее состояние соединения. |
| current_connection | Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode |
| connection_asgmt_mode | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде<br/>            <br/>            Существует следующие типы соединений:<br/>            <br/>            - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную.<br/>            <br/>            - Соединение по умолчанию — это соединение, используемое по умолчанию для некоторого потока.<br/>              Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение.<br/>              Для каждого потока может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode.<br/>              Такие соединения могут быть созданы вручную методом EmailClient.CreateConnection(createAsDefaultConnection = true).<br/>              Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение.<br/>              <br/>            - Независимые соединения — это соединения, не связанные с потоками. Их можно создавать вручную и они должны использоваться явно в качестве параметра метода.<br/>              Такие соединения могут быть созданы вручную методом EmailClient.CreateConnection() или методом EmailClient.CreateConnection(createAsDefaultConnection = false).<br/>            <br/>            Существуют следующие типы распределения соединений:<br/>            <br/>            - ConnectionAsgmtType.UseMainOrDefault<br/>            <br/>            Этот режим используется по умолчанию в почтовых клиентах.<br/>            Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было передано явно в качестве параметра метода.<br/>            Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом.<br/>            Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection.<br/>            Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке.<br/>            Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке.<br/>            Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection.<br/>            Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать.<br/>            Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток.<br/>            Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования.<br/>            Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к неправильному поведению программы.<br/>            Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, выполняющегося в потоке.<br/>            <br/>            - ConnectionAsgmtType.UseMain<br/>            <br/>            Почтовый клиент использует основное соединение для всех операций из нескольких потоков.<br/>            Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом.<br/>            Пользователь не может создавать соединения по умолчанию.<br/>            Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection.<br/>            Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать.<br/>            Пользователь может дополнительно создавать любое количество соединений.<br/>            <br/>            - ConnectionAsgmtType.UseDefault<br/>            <br/>            Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение в этом режиме не используется.<br/>            Если соединение по умолчанию не было создано для некоторого потока (первый вызов метода почтового клиента),<br/>            почтовый клиент создаёт соединение по умолчанию неявно для потока перед выполнением первой операции.<br/>            Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, так как они создаются автоматически.<br/>            Когда соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке.<br/>            Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection.<br/>            Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать.<br/>            Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток.<br/>            Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования.<br/>            Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к неправильному поведению программы.<br/>            Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, выполняющегося в потоке. |
| use_multi_connection | Получает или задает значение, которое указывает, должен ли клиент использовать несколько соединений для сильно нагруженных операций. <br/>            Обратите внимание, использование этого режима не обязательно приводит к повышению производительности. |
| connections_quantity | Получает или задает количество соединений в режиме мультисоединений |
| разделитель | Получает или задает разделитель иерархии папок. |
| auto_commit | Указывает, выполняются ли операции фиксации автоматически <br/>            когда папка изменяется или перед закрытием соединения. |
| support_old_server | Указывает, необходимо ли поддерживать старые серверы при получении сообщений. |
| read_only | Получает или задает значение, которое указывает, разрешены ли изменения постоянного состояния почтового ящика, включая состояние отдельного пользователя. |
| gm_ext_1_supported | Определяет, поддерживается ли расширение Google X-GM-EXT-1 |
| thread_algorithms | Получает поддерживаемые алгоритмы ветвления. |
| thread_supported | Получает информацию о том, поддерживается ли команда Thread |
| sort_supported | Получает информацию о том, поддерживается ли команда Sort |
| quota_supported | Получает информацию о том, поддерживается ли квота |
| extended_list_supported | Получает информацию о том, поддерживается ли расширение команды LIST<br/>            Подробнее https://tools.ietf.org/html/rfc5258 |
| special_use_supported | Получает информацию о том, поддерживаются ли почтовые ящики Special-Use<br/>            Подробнее: https://tools.ietf.org/html/rfc6154 |
| id_supported | Получает информацию о том, поддерживается ли расширение ID<br/>            Подробнее: https://tools.ietf.org/html/rfc2971 |
| namespace_supported | Получает информацию о том, поддерживается ли расширение NAMESPACE<br/>            Подробнее: https://tools.ietf.org/html/rfc2342 |
| unselect_supported | Получает информацию о том, поддерживается ли расширение UNSELECT<br/>            Подробнее: https://tools.ietf.org/html/rfc2342 |
| sasl_ir_supported | Получает информацию о том, поддерживается ли расширение SASL Initial Client Response<br/>            Подробнее: https://tools.ietf.org/html/rfc4959 |
| move_supported | Получает информацию о том, поддерживается ли расширение MOVE<br/>            Подробнее: https://tools.ietf.org/html/rfc6851 |
| condstore_supported | Получает информацию о том, поддерживается ли расширение CONDSTORE<br/>            Подробнее: https://tools.ietf.org/html/rfc7162 |
| qresync_supported | Получает информацию о том, поддерживается ли расширение QRESYNC<br/>            Подробнее: https://tools.ietf.org/html/rfc7162 |
| annotate_supported | Получает информацию о том, поддерживается ли расширение ANNOTATE<br/>            Подробнее: https://tools.ietf.org/html/rfc5257 |
| uid_plus_supported | Получает информацию о том, поддерживается ли расширение UIDPLUS<br/>            Подробнее: https://tools.ietf.org/html/rfc4315 |
| enable_supported | Получает информацию о том, поддерживается ли расширение ENABLE<br/>            Подробнее: https://tools.ietf.org/html/rfc5161 |
| children_supported | Получает информацию о том, поддерживается ли расширение CHILDREN<br/>            Подробнее: https://tools.ietf.org/html/rfc3348 |
| e_search_supported | Получает информацию о том, поддерживается ли расширение ESEARCH<br/>            Подробнее: https://tools.ietf.org/html/rfc4731 |
| compress_supported | Получает информацию о том, поддерживается ли расширение COMPRESS<br/>            Подробнее: https://tools.ietf.org/html/rfc4978 |
| server_supported_compression | Получает информацию о типах сжатия, поддерживаемых сервером.<br/>            Подробнее: https://tools.ietf.org/html/rfc4978 |
| exchange_id_automatically | Получает или задает значение, указывающее, следует ли клиенту автоматически представлять информацию о себе серверу. <br/>            Подробнее: https://tools.ietf.org/html/rfc2971 |
| client_identification_info | Получает или задает информацию об идентификации клиента<br/>            Подробнее: https://tools.ietf.org/html/rfc2971 |
| server_identification_info | Получает информацию об идентификации сервера<br/>            Подробнее: https://tools.ietf.org/html/rfc2971 |
| mailbox_info | Получает набор почтовых ящиков специального назначения<br/>            Подробнее: http://tools.ietf.org/html/rfc6154 и https://tools.ietf.org/html/rfc8457 |
| default_folder | Папка по умолчанию для ImapClients |
| current_folder | Получает текущую папку |
| allowed_authentication | Получает или задает перечисление типов аутентификации, разрешённых пользователем |
| supported_authentication | Получает перечисление типов аутентификации, поддерживаемых сервером |
## Методы
| Имя | Описание |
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
| create_folder(folder_name) |  |
| delete_folder(connection, folder_name) |  |
| delete_folder(folder_name) |  |
| delete_message(connection, sequence_number) |  |
| delete_message(connection, unique_id) |  |
| delete_message(sequence_number) |  |
| delete_message(unique_id) |  |
| delete_message(connection, sequence_number, modification_sequence) |  |
| delete_message(connection, unique_id, modification_sequence) |  |
| delete_message(sequence_number, modification_sequence) |  |
| delete_message(unique_id, modification_sequence) |  |
| delete_message(unique_id, commit_now) |  |
| delete_message(connection, unique_id, commit_now) |  |
| delete_message(unique_id, modification_sequence, commit_now) |  |
| delete_message(connection, unique_id, modification_sequence, commit_now) |  |
| delete_messages(connection, sequence_set) |  |
| delete_messages(connection, uid_set) |  |
| delete_messages(sequence_set) |  |
| delete_messages(uid_set) |  |
| delete_messages(connection, sequence_set, modification_sequence) |  |
| delete_messages(connection, uid_set, modification_sequence) |  |
| delete_messages(sequence_set, modification_sequence) |  |
| delete_messages(uid_set, modification_sequence) |  |
| delete_messages(uid_set, commit_now) |  |
| delete_messages(connection, uid_set, commit_now) |  |
| delete_messages(uid_set, modification_sequence, commit_now) |  |
| delete_messages(connection, uid_set, modification_sequence, commit_now) |  |
| delete_messages(connection, start_sequence, end_sequence) |  |
| delete_messages(connection, start_uid, end_uid) |  |
| delete_messages(start_sequence, end_sequence) |  |
| delete_messages(start_uid, end_uid) |  |
| delete_messages(connection, start_sequence, end_sequence, modification_sequence) |  |
| delete_messages(connection, start_uid, end_uid, modification_sequence) |  |
| delete_messages(start_sequence, end_sequence, modification_sequence) |  |
| delete_messages(start_uid, end_uid, modification_sequence) |  |
| delete_messages(start_uid, end_uid, commit_now) |  |
| delete_messages(connection, start_uid, end_uid, commit_now) |  |
| delete_messages(start_uid, end_uid, modification_sequence, commit_now) |  |
| delete_messages(connection, start_uid, end_uid, modification_sequence, commit_now) |  |
| delete_messages(connection, message_info_set) |  |
| delete_messages(message_info_set) |  |
| delete_messages(connection, message_info_set, modification_sequence) |  |
| delete_messages(message_info_set, modification_sequence) |  |
| delete_messages(message_info_set, commit_now) |  |
| delete_messages(connection, message_info_set, commit_now) |  |
| delete_messages(message_info_set, modification_sequence, commit_now) |  |
| delete_messages(connection, message_info_set, modification_sequence, commit_now) |  |
| exist_folder(folder_name) |  |
| exist_folder(folder_name, folder_info) |  |
| exist_folder(connection, folder_name) |  |
| exist_folder(connection, folder_name, folder_info) |  |
| fetch_attachment(connection, sequence_number, attachment_name) |  |
| fetch_attachment(sequence_number, attachment_name) |  |
| fetch_message(connection, sequence_number) |  |
| fetch_message(connection, sequence_number, ignore_attachment) |  |
| получить_сообщение(sequence_number) |  |
| fetch_message(sequence_number, ignore_attachment) |  |
| fetch_message(connection, unique_id) |  |
| fetch_message(unique_id) |  |
| получить_сообщения(sequence_numbers) |  |
| получить_сообщения(uids) |  |
| получить_сообщения(connection, sequence_numbers) |  |
| получить_сообщения(connection, uids) |  |
| get_folder_info(connection, folder_name) |  |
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
| list_folders() |  |
| list_folders(parent_folder) |  |
| list_folders(load_full_info) |  |
| list_folders(parent_folder, load_full_info) |  |
| list_folders(connection, parent_folder, load_full_info) |  |
| list_folders(parent_folder, load_full_info, options, return_options) |  |
| list_folders(connection, parent_folder, load_full_info, options, return_options) |  |
| list_message(connection, sequence_number, message_extra_fields) |  |
| list_message(connection, sequence_number) |  |
| list_message(sequence_number, message_extra_fields) |  |
| list_message(sequence_number) |  |
| list_message(connection, unique_id, message_extra_fields) |  |
| list_message(connection, unique_id) |  |
| list_message(unique_id) |  |
| list_message(unique_id, message_extra_fields) |  |
| list_messages(folder_name, fields_list, max_number_of_messages) |  |
| list_messages(connection, folder_name, fields_list, max_number_of_messages) |  |
| list_messages(folder_name, unique_id_lst) |  |
| list_messages(folder_name, sequence_number_lst) |  |
| list_messages(connection, folder_name, unique_id_lst) |  |
| list_messages(connection, folder_name, sequence_number_lst) |  |
| list_messages(соединение, имя_папки, последовательность_модификации, рекурсивный_запрос, дополнительные_поля_сообщения) |  |
| list_messages(connection) |  |
| list_messages(соединение, имя_папки) |  |
| list_messages(соединение, рекурсивный_запрос) |  |
| list_messages(соединение, последовательность_модификации) |  |
| list_messages(соединение, имя_папки, рекурсивный_запрос) |  |
| list_messages() |  |
| list_messages(дополнительные_поля_сообщения) |  |
| list_messages(рекурсивный_запрос) |  |
| list_messages(имя_папки) |  |
| list_messages(имя_папки, рекурсивный_запрос) |  |
| list_messages(имя_папки, рекурсивный_запрос, дополнительные_поля_сообщения) |  |
| list_messages(последовательность_модификации) |  |
| list_messages(соединение, имя_папки, запрос, максимальное_количество_сообщений) |  |
| list_messages(connection, query) |  |
| list_messages(соединение, запрос, максимальное_количество_сообщений) |  |
| list_messages(query) |  |
| list_messages(имя_папки, запрос, максимальное_количество_сообщений) |  |
| list_messages(запрос, максимальное_количество_сообщений) |  |
| list_messages(соединение, максимальное_количество_сообщений) |  |
| list_messages(максимальное_количество_сообщений) |  |
| list_messages_by_page(элементов_на_странице, settings) |  |
| list_messages_by_page(элементов_на_странице, смещение_страницы, settings) |  |
| list_messages_by_page(информация_о_странице, settings) |  |
| list_messages_by_page(запрос, информация_о_странице, settings) |  |
| move_folder(новая_родительская_папка, имя_папки) |  |
| move_folder(соединение, новая_родительская_папка, имя_папки) |  |
| move_message(соединение, номер_последовательности, имя_папки, подтвердить_удаления) |  |
| move_message(соединение, уникальный_идентификатор, имя_папки, подтвердить_удаления) |  |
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
| переместить_сообщения(набор_информации_сообщения, имя_папки) |  |
| удалить_флаги_сообщения(соединение, номер_последовательности, флаги) |  |
| удалить_флаги_сообщения(соединение, уникальный_ид, флаги) |  |
| удалить_флаги_сообщения(номер_последовательности, флаги) |  |
| удалить_флаги_сообщения(уникальный_ид, флаги) |  |
| удалить_флаги_сообщения(соединение, номер_последовательности, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(соединение, уникальный_ид, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(номер_последовательности, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(уникальный_ид, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(начальный_uid, конечный_uid, флаги) |  |
| удалить_флаги_сообщения(начальная_последовательность, конечная_последовательность, флаги) |  |
| удалить_флаги_сообщения(соединение, начальный_uid, конечный_uid, флаги) |  |
| удалить_флаги_сообщения(соединение, начальная_последовательность, конечная_последовательность, флаги) |  |
| удалить_флаги_сообщения(начальный_uid, конечный_uid, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(начальная_последовательность, конечная_последовательность, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(соединение, начальный_uid, конечный_uid, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(соединение, начальная_последовательность, конечная_последовательность, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(набор_uid, флаги) |  |
| удалить_флаги_сообщения(набор_последовательностей, флаги) |  |
| удалить_флаги_сообщения(соединение, набор_uid, флаги) |  |
| удалить_флаги_сообщения(соединение, набор_последовательностей, флаги) |  |
| удалить_флаги_сообщения(набор_uid, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(набор_последовательностей, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(соединение, набор_uid, флаги, последовательность_модификации) |  |
| удалить_флаги_сообщения(соединение, набор_последовательностей, флаги, последовательность_модификации) |  |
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

### См. также

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

