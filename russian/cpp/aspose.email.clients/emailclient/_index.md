---
title: "Aspose::Email::Clients::EmailClient класс"
linktitle: "EmailClient"
articleTitle: "EmailClient"
second_title: "Aspose.Email for C++"
description: "Представляет клиент, который создает соединение с сервером, используя учетные данные хоста."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients/emailclient/
---

## EmailClient class

Представляет клиент, который создает соединение с сервером, используя учетные данные хоста.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmailClient (9 overloads)](./emailclient/) | Инициализирует новый экземпляр класса EmailClient. |

## Методы

| Имя | Описание |
| --- | --- |
| [CancelAsyncOperation](./cancelasyncoperation/) | Отменяет асинхронную операцию. Этот метод используется только с операциями APM, также известными как методы Begin/End. Пожалуйста, не используйте этот метод с операциями TAP! |
| [ConnectionFinalize](./connectionfinalize/) | Выполняет операцию завершения для указанного соединения. |
| [CreateConnection (2 overloads)](./createconnection/) | Создает новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). Вызов этого метода похож на вызов CreateConnection(createAsDefaultConnection = false). Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode. |
| [Dispose (2 overloads)](./dispose/) | Завершает все операции с сервером. |
| [EndGroupOperation](./endgroupoperation/) | Ожидает завершения ожидающей асинхронной операции. |
| [get_AccessToken](./get_accesstoken/) | Получает токен доступа. |
| [get_ClientCertificates](./get_clientcertificates/) | Содержит коллекцию сертификатов клиентов |
| [get_ConnectionAsgmtMode](./get_connectionasgmtmode/) | Получает значение, определяющее режим распределения соединений в многопоточной среде |
| [get_ConnectionCheckupPeriod](./get_connectioncheckupperiod/) | Период проверки соединения в миллисекундах. Значение по умолчанию — 5 минут. |
| [get_ConnectionPool](./get_connectionpool/) | Получает пул соединений для клиента |
| [get_ConnectionsQuantity](./get_connectionsquantity/) | Получает количество соединений в режиме множественного соединения |
| [get_ConnectionState](./get_connectionstate/) | Получает текущее состояние соединения. |
| [get_Credentials](./get_credentials/) |  |
| [get_CurrentConnection](./get_currentconnection/) | Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode |
| [get_DefaultEncoding](./get_defaultencoding/) | Получает кодировку по умолчанию для почтового клиента |
| [get_DefaultPort](./get_defaultport/) | Получает порт по умолчанию для клиента |
| [get_EnableLogger](./get_enablelogger/) | Получает значение, позволяющее включить/отключить журналирование |
| [get_GreetingTimeout](./get_greetingtimeout/) | Получает тайм-аут приветствия, используемый при установлении соединения. Обратите внимание, тайм-аут приветствия не может быть бесконечным. |
| [get_Host](./get_host/) | Получает имя хоста. |
| [get_LogFileName](./get_logfilename/) | Получает имя файла журнала |
| [get_Logger](./get_logger/) |  |
| [get_Password](./get_password/) | Получает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент. |
| [get_Port](./get_port/) | Получает порт. |
| [get_Proxy](./get_proxy/) | Получает прокси для клиента |
| [get_SecurityOptions](./get_securityoptions/) | Режим безопасности для почтового клиента |
| [get_SupportedEncryption](./get_supportedencryption/) | Defines the versions of SSL/TLS encryption protocols to be used. PLEASE PAY YOUR ATTENTION, you may set only those versions of protocol, which are supported by .net framework. IF SOME VERSIONS OF PROTOCOL ARE NOT SUPPORTED BY YOUR CURRENT VERSION OF .NET FRAMEWORK, THEY WILL BE IGNORED AND SKIPPED. IT MAY LEAD TO DOWNGRADE TLS SECURITY LEVEL. IN THIS CASE EXCEPTION WON'T BE GENERATED!!! Please, see EncryptionProtocols documentation for more details. Please use SetSupportedEncryptionUnsafe method if you want to set the encryption protocols without any compatibility checks. Default value is: Tls | Tls11 | Tls12 | Tls13 (в случае, если ваша текущая версия .net framework поддерживает эти версии TLS) |
| [get_Timeout](./get_timeout/) | Получает тайм-аут для почтовых операций |
| [get_TokenProvider](./get_tokenprovider/) | Получает TokenProvider, позволяющий получить токен доступа. |
| [get_UseAuthentication](./get_useauthentication/) | Указывает, используется ли аутентификация. |
| [get_UseDateInLogFileName](./get_usedateinlogfilename/) | Получает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/) | Получает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. Эта опция используется только с аутентификацией NTLM! |
| [get_UseMultiConnection](./get_usemulticonnection/) | Получает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности. |
| [get_UsePipelining](./get_usepipelining/) | Получает объект, указывающий, включён ли режим конвейеризации. |
| [get_Username](./get_username/) | Получает имя пользователя. |
| [GetCapabilities](./getcapabilities/) |  |
| [InitializeConnectionPool](./initializeconnectionpool/) |  |
| [initializeLogger](./initializelogger/) |  |
| [Noop (3 overloads)](./noop/) | Команда «No operation» |
| [ResetLogSettings](./resetlogsettings/) | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [set_AccessToken](./set_accesstoken/) | Устанавливает токен доступа. |
| [set_ConnectionAsgmtMode](./set_connectionasgmtmode/) | Устанавливает значение, определяющее режим распределения соединений в многопоточной среде |
| [set_ConnectionCheckupPeriod](./set_connectioncheckupperiod/) | Период проверки соединения в миллисекундах. Значение по умолчанию — 5 минут. |
| [set_ConnectionPool](./set_connectionpool/) | Устанавливает пул соединений для клиента |
| [set_ConnectionsQuantity](./set_connectionsquantity/) | Устанавливает количество соединений в режиме множественных соединений |
| [set_Credentials](./set_credentials/) |  |
| [set_DefaultEncoding](./set_defaultencoding/) | Устанавливает кодировку по умолчанию для почтового клиента |
| [set_EnableLogger](./set_enablelogger/) | Устанавливает значение, позволяющее включать/выключать журналирование |
| [set_GreetingTimeout](./set_greetingtimeout/) | Устанавливает тайм-аут приветствия, используемый при установлении соединения. Обратите внимание, тайм-аут приветствия не может быть бесконечным. |
| [set_Host](./set_host/) | Устанавливает имя хоста. |
| [set_LogFileName](./set_logfilename/) | Устанавливает имя файла журнала |
| [set_Logger](./set_logger/) |  |
| [set_Password](./set_password/) | Устанавливает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент. |
| [set_Port](./set_port/) | Устанавливает порт. |
| [set_Proxy](./set_proxy/) | Устанавливает прокси для клиента |
| [set_SecurityOptions](./set_securityoptions/) | Режим безопасности для почтового клиента |
| [set_SupportedEncryption](./set_supportedencryption/) | Defines the versions of SSL/TLS encryption protocols to be used. PLEASE PAY YOUR ATTENTION, you may set only those versions of protocol, which are supported by .net framework. IF SOME VERSIONS OF PROTOCOL ARE NOT SUPPORTED BY YOUR CURRENT VERSION OF .NET FRAMEWORK, THEY WILL BE IGNORED AND SKIPPED. IT MAY LEAD TO DOWNGRADE TLS SECURITY LEVEL. IN THIS CASE EXCEPTION WON'T BE GENERATED!!! Please, see EncryptionProtocols documentation for more details. Please use SetSupportedEncryptionUnsafe method if you want to set the encryption protocols without any compatibility checks. Default value is: Tls | Tls11 | Tls12 | Tls13 (в случае, если ваша текущая версия .net framework поддерживает эти версии TLS) |
| [set_Timeout](./set_timeout/) | Устанавливает тайм-аут для почтовых операций |
| [set_TokenProvider](./set_tokenprovider/) | Устанавливает TokenProvider, позволяющий получать токен доступа. |
| [set_UseAuthentication](./set_useauthentication/) | Указывает, используется ли аутентификация. |
| [set_UseDateInLogFileName](./set_usedateinlogfilename/) | Устанавливает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/) | Устанавливает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. Эта опция используется только с аутентификацией NTLM! |
| [set_UseMultiConnection](./set_usemulticonnection/) | Устанавливает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности. |
| [set_UsePipelining](./set_usepipelining/) | Устанавливает объект, указывающий, включён ли режим конвейеризации. |
| [set_Username](./set_username/) | Устанавливает имя пользователя. |
| [SetCredentials](./setcredentials/) |  |
| [SetSupportedEncryptionUnsafe](./setsupportedencryptionunsafe/) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. Этот метод небезопасен и устанавливает протоколы шифрования без каких-либо проверок совместимости. Используйте свойство SupportedEncryption, чтобы безопасно задавать только те протоколы, которые точно поддерживаются .net framework. Обратите внимание, если ваш текущий .net framework не поддерживает этот уровень безопасности, при попытке установить соединение с сервером будет выброшено исключение. |
| [ValidateCredentials](./validatecredentials/) | Проверяет, действительны ли учётные данные |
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

