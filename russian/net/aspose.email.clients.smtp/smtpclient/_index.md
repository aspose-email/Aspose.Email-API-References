---
title: "Класс SmtpClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Smtp.SmtpClient class. Представляет клиент SMTP (Simple Mail Transfer Protocol), который отправляет электронные сообщения на указанный SMTP‑сервер"
type: docs
weight: 15950
url: /ru/net/aspose.email.clients.smtp/smtpclient/
---
## SmtpClient class

Представляет клиент SMTP (Simple Mail Transfer Protocol), который отправляет сообщения электронной почты на указанный SMTP‑сервер.

```csharp
public sealed class SmtpClient : EmailClient, IAsyncSmtpClient, IMailTransferAgent
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SmtpClient](smtpclient/#constructor)() | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_1)(string) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_3)(string, int) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_2)(string, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_4)(string, int, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_12)(string, string, ITokenProvider) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_14)(string, string, string) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_5)(string, int, string, ITokenProvider) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_7)(string, int, string, string) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_13)(string, string, ITokenProvider, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_16)(string, string, string, bool) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_15)(string, string, string, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_6)(string, int, string, ITokenProvider, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_9)(string, int, string, string, bool) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_11)(string, int, string, string, RemoteCertificateValidationCallback) | Инициализирует новый экземпляр класса `SmtpClient` |
| [SmtpClient](smtpclient/#constructor_8)(string, int, string, string, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_17)(string, string, string, bool, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |
| [SmtpClient](smtpclient/#constructor_10)(string, int, string, string, bool, SecurityOptions) | Инициализирует новый экземпляр класса `SmtpClient`. |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [AccessToken](../../aspose.email.clients/emailclient/accesstoken/) { get; set; } | Получает или задает токен доступа. |
| [AllowedAuthentication](../../aspose.email.clients.smtp/smtpclient/allowedauthentication/) { get; set; } | Получает или задает перечисление разрешённых пользователем типов аутентификации |
| virtual [ClientCertificates](../../aspose.email.clients/emailclient/clientcertificates/) { get; } | Содержит коллекцию сертификатов клиентов |
| virtual [ConnectionAsgmtMode](../../aspose.email.clients/emailclient/connectionasgmtmode/) { get; set; } | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. - Соединение по умолчанию — это соединение по умолчанию для некоторого потока. Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение. Для каждого потока может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode. Эти соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection(createAsDefaultConnection = true). Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение. - Независимые соединения — это соединения, не связанные с потоками. Они могут быть созданы вручную и должны использоваться явно в качестве параметра метода. Эти соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection() или метода EmailClient.CreateConnection(createAsDefaultConnection = false). Существуют следующие типы распределения соединений: - ConnectionAsgmtType.UseMainOrDefault. Этот режим используется по умолчанию в почтовых клиентах. Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было явно передано в качестве параметра метода. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection. Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основные и не по умолчанию), он должен явно передать это соединение в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, который выполняется в потоке. - ConnectionAsgmtType.UseMain. Почтовый клиент использует основное соединение для всех операций из нескольких потоков. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь не может создавать соединения по умолчанию. Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основные и не по умолчанию), он должен явно передать это соединение в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. - ConnectionAsgmtType.UseDefault. Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение не используется в этом режиме. Если соединение по умолчанию не было создано для некоторого потока (при первом вызове метода почтового клиента), почтовый клиент неявно создаёт соединение по умолчанию для потока перед выполнением первой операции. Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, потому что они создаются автоматически. Когда соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основные и не по умолчанию), он должен явно передать это соединение в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, который выполняется в потоке. |
| virtual [ConnectionCheckupPeriod](../../aspose.email.clients/emailclient/connectioncheckupperiod/) { get; set; } | Период проверки соединения в миллисекундах. Значение по умолчанию — 5 мин. |
| virtual [ConnectionsQuantity](../../aspose.email.clients/emailclient/connectionsquantity/) { get; set; } | Получает или задает количество соединений в режиме многопоточного соединения. |
| [ConnectionState](../../aspose.email.clients/emailclient/connectionstate/) { get; } | Получает текущее состояние соединения. |
| virtual [CurrentConnection](../../aspose.email.clients/emailclient/currentconnection/) { get; } | Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode. |
| override [DefaultPort](../../aspose.email.clients.smtp/smtpclient/defaultport/) { get; } | Получает порт по умолчанию для клиента. |
| [DeliveryMethod](../../aspose.email.clients.smtp/smtpclient/deliverymethod/) { get; set; } | Получает или задает метод доставки. |
| [EnableLogger](../../aspose.email.clients/emailclient/enablelogger/) { get; set; } | Получает или задает значение, позволяющее включать/выключать журналирование. |
| [GreetingTimeout](../../aspose.email.clients/emailclient/greetingtimeout/) { get; set; } | Получает или задает тайм‑аут приветствия, используемый при установке соединения. Обратите внимание, тайм‑аут приветствия не может быть бесконечным. Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователи должны использовать свойство [`Timeout`](../../aspose.email.clients/emailclient/timeout/). Значения этого свойства должны иметь большие интервалы, чтобы не препятствовать длительным операциям. Однако в некоторых случаях, если EmailClient использует только свойство Timeout, установка соединения может занять много времени. Например, почтовый клиент может использовать автоматический режим установки соединения. В этом режиме клиент проходит все возможные параметры соединения, пока соединение не будет установлено. SMTP, IMAP и POP3 серверы при корректной установке соединения отправляют клиенту строку приветствия. Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. Если режим соединения не совпадает (например, сервер ожидает неявное SSL‑соединение, а клиент пытается установить незащищённое или явное SSL‑соединение), сервер не отправит строку приветствия. В этом случае пользователь будет ждать долго, пока тайм‑аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм‑аут для строки приветствия и сократить время автоматической установки соединения. |
| [HelloMessage](../../aspose.email.clients.smtp/smtpclient/hellomessage/) { get; set; } | Получает или задает строку HELO/EHLO. |
| virtual [Host](../../aspose.email.clients/emailclient/host/) { get; set; } | Получает или задает имя хоста. |
| [LogFileName](../../aspose.email.clients/emailclient/logfilename/) { get; set; } | Получает или задает имя файла журнала. |
| virtual [Password](../../aspose.email.clients/emailclient/password/) { get; set; } | Получает или задает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент. |
| [PickupDirectoryLocation](../../aspose.email.clients.smtp/smtpclient/pickupdirectorylocation/) { get; set; } | Получает или задает каталог, в котором приложения сохраняют почтовые сообщения для обработки локальным SMTP‑сервером. Обратите внимание: допускается только абсолютный путь. |
| virtual [Port](../../aspose.email.clients/emailclient/port/) { get; set; } | Получает или задает порт. |
| virtual [Proxy](../../aspose.email.clients/emailclient/proxy/) { get; set; } | Получает или задает прокси для клиента. |
| virtual [SecurityOptions](../../aspose.email.clients/emailclient/securityoptions/) { get; set; } | Режим безопасности для почтового клиента |
| [SmtpQueueLocation](../../aspose.email.clients.smtp/smtpclient/smtpqueuelocation/) { get; set; } | Получает или задает каталог, в котором приложения сохраняют почтовые сообщения для обработки при отправке в очереди SMTP. Обратите внимание: допускается только абсолютный путь. |
| [SupportedAuthentication](../../aspose.email.clients.smtp/smtpclient/supportedauthentication/) { get; } | Получает перечисление типов аутентификации, поддерживаемых сервером. |
| virtual [SupportedEncryption](../../aspose.email.clients/emailclient/supportedencryption/) { get; set; } | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживает .net framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЕТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ .NET FRAMEWORK, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [`EncryptionProtocols`](../../aspose.email.clients.base/encryptionprotocols/) для получения более подробной информации. Пожалуйста, используйте метод [`SetSupportedEncryptionUnsafe`](../../aspose.email.clients/emailclient/setsupportedencryptionunsafe/), если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls &#x7C; Tls11 &#x7C; Tls12 &#x7C; Tls13 (если ваша текущая версия .net framework поддерживает эти версии TLS) |
| [Timeout](../../aspose.email.clients/emailclient/timeout/) { get; set; } | Получает или задает тайм‑аут для почтовых операций. |
| [TokenProvider](../../aspose.email.clients/emailclient/tokenprovider/) { get; set; } | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| virtual [UseAuthentication](../../aspose.email.clients/emailclient/useauthentication/) { get; set; } | Указывает, используется ли аутентификация. |
| [UseDateInLogFileName](../../aspose.email.clients/emailclient/usedateinlogfilename/) { get; set; } | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| override [UseDefaultCredentials](../../aspose.email.clients.smtp/smtpclient/usedefaultcredentials/) { get; set; } | Получает или задает логическое значение, контролирующее, отправляются ли DefaultCredentials с запросами. |
| virtual [UseMultiConnection](../../aspose.email.clients/emailclient/usemulticonnection/) { get; set; } | Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности. |
| virtual [UsePipelining](../../aspose.email.clients/emailclient/usepipelining/) { get; set; } | Получает или задает объект, указывающий, включён ли режим конвейеризации. |
| virtual [Username](../../aspose.email.clients/emailclient/username/) { get; set; } | Получает или задает имя пользователя. |
| [UseTnef](../../aspose.email.clients.smtp/smtpclient/usetnef/) { get; set; } | Получает или задает логическое значение, которое определяет, отправляются ли сообщения в формате TNEF. Обратите внимание, что теперь сообщение отправляется в формате TNEF, когда при загрузке сообщение содержит tnef. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/)() | Создает новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). Вызов этого метода аналогичен вызову CreateConnection(createAsDefaultConnection = false). Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode. |
| virtual [CreateConnection](../../aspose.email.clients/emailclient/createconnection/)(bool) | Создает новое (по умолчанию или независимое) соединение для операций. Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode. |
| virtual [Dispose](../../aspose.email.clients/emailclient/dispose/)() | Завершает все операции с сервером. |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_3)(string, MailAddressCollection, MailMessage) | Пересылает указанное сообщение получателю |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_4)(string, MailAddressCollection, Stream) | Пересылает указанное сообщение получателю |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_5)(string, string, MailMessage) | Пересылает указанное сообщение получателю |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward)(IConnection, string, MailAddressCollection, MailMessage) | Пересылает указанное сообщение получателю |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_1)(IConnection, string, MailAddressCollection, Stream) | Пересылает указанное сообщение получателю |
| [Forward](../../aspose.email.clients.smtp/smtpclient/forward/#forward_2)(IConnection, string, string, MailMessage) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_6)(string, MailAddressCollection, MailMessage) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_8)(string, MailAddressCollection, Stream) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_10)(string, string, MailMessage) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync)(IConnection, string, MailAddressCollection, MailMessage) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_2)(IConnection, string, MailAddressCollection, Stream) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_4)(IConnection, string, string, MailMessage) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_7)(string, MailAddressCollection, MailMessage, CancellationToken) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_9)(string, MailAddressCollection, Stream, CancellationToken) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_11)(string, string, MailMessage, CancellationToken) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_1)(IConnection, string, MailAddressCollection, MailMessage, CancellationToken) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_3)(IConnection, string, MailAddressCollection, Stream, CancellationToken) | Пересылает указанное сообщение получателю |
| [ForwardAsync](../../aspose.email.clients.smtp/smtpclient/forwardasync/#forwardasync_5)(IConnection, string, string, MailMessage, CancellationToken) | Пересылает указанное сообщение получателю |
| virtual [GetCapabilities](../../aspose.email.clients/emailclient/getcapabilities/)() |  |
| override [Noop](../../aspose.email.clients.smtp/smtpclient/noop/#noop)() | Команда 'No operation' |
| override [Noop](../../aspose.email.clients.smtp/smtpclient/noop/#noop_1)(IConnection) | Команда 'No operation' |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync)() | Команда 'No operation' |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync_3)(CancellationToken) | Команда 'No operation' |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync_1)(IConnection) | Команда 'No operation' |
| [NoopAsync](../../aspose.email.clients.smtp/smtpclient/noopasync/#noopasync_2)(IConnection, CancellationToken) | Команда 'No operation' |
| [ResetLogSettings](../../aspose.email.clients/emailclient/resetlogsettings/)() | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_8)(IEnumerable&lt;MailMessage&gt;) | Отправить указанные сообщения. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_5)(MailMessage) | Отправьте указанное сообщение. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_6)(MailMessageCollection) | Отправьте указанную коллекцию сообщений. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_7)(params MailMessage[]) | Отправьте указанное сообщение. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_3)(IConnection, IEnumerable&lt;MailMessage&gt;) | Отправить указанные сообщения. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send)(IConnection, MailMessage) | Отправьте указанное сообщение. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_1)(IConnection, MailMessageCollection) | Отправьте указанную коллекцию сообщений. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_2)(IConnection, params MailMessage[]) | Отправьте указанное сообщение. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_9)(string, string, string, string) | Создает и отправляет указанное сообщение. |
| [Send](../../aspose.email.clients.smtp/smtpclient/send/#send_4)(IConnection, string, string, string, string) | Создает и отправляет указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_16)(IEnumerable&lt;MailMessage&gt;) | Отправить указанные сообщения. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_11)(MailMessage) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_13)(MailMessageCollection) | Отправьте указанную коллекцию сообщений. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_15)(params MailMessage[]) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_10)(SmtpSend) |  |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_20)(CancellationToken, params MailMessage[]) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_5)(IConnection, IEnumerable&lt;MailMessage&gt;) | Отправить указанные сообщения. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync)(IConnection, MailMessage) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_2)(IConnection, MailMessageCollection) | Отправьте указанную коллекцию сообщений. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_4)(IConnection, params MailMessage[]) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_17)(IEnumerable&lt;MailMessage&gt;, CancellationToken) | Отправить указанные сообщения. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_12)(MailMessage, CancellationToken) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_14)(MailMessageCollection, CancellationToken) | Отправьте указанную коллекцию сообщений. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_9)(IConnection, CancellationToken, params MailMessage[]) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_6)(IConnection, IEnumerable&lt;MailMessage&gt;, CancellationToken) | Отправить указанные сообщения. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_1)(IConnection, MailMessage, CancellationToken) | Отправьте указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_3)(IConnection, MailMessageCollection, CancellationToken) | Отправьте указанную коллекцию сообщений. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_18)(string, string, string, string) | Создает и отправляет указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_7)(IConnection, string, string, string, string) | Создает и отправляет указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_19)(string, string, string, string, CancellationToken) | Создает и отправляет указанное сообщение. |
| [SendAsync](../../aspose.email.clients.smtp/smtpclient/sendasync/#sendasync_8)(IConnection, string, string, string, string, CancellationToken) | Создает и отправляет указанное сообщение. |
| [SendToQueue](../../aspose.email.clients.smtp/smtpclient/sendtoqueue/)(IEnumerable&lt;MailMessage&gt;) | Добавить сообщения в очередь |
| [SetSupportedEncryptionUnsafe](../../aspose.email.clients/emailclient/setsupportedencryptionunsafe/)(EncryptionProtocols) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. Этот метод небезопасен и устанавливает протоколы шифрования без каких-либо проверок совместимости. Используйте свойство [`SupportedEncryption`](../../aspose.email.clients/emailclient/supportedencryption/), чтобы безопасно задавать только те протоколы, которые точно поддерживаются .net framework. Обратите внимание, что если ваш текущий .net framework не поддерживает этот уровень безопасности, при попытке установить соединение с сервером будет выброшено исключение. |
| override [ValidateCredentials](../../aspose.email.clients.smtp/smtpclient/validatecredentials/#validatecredentials)() | Выполняет проверку учетных данных |
| [ValidateCredentials](../../aspose.email.clients.smtp/smtpclient/validatecredentials/#validatecredentials_1)(IConnection) | Выполняет проверку учетных данных |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync)() | Выполняет проверку учетных данных |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync_3)(CancellationToken) | Выполняет проверку учетных данных |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync_1)(IConnection) | Выполняет проверку учетных данных |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/smtpclient/validatecredentialsasync/#validatecredentialsasync_2)(IConnection, CancellationToken) | Выполняет проверку учетных данных |
| static [CreateAsync](../../aspose.email.clients.smtp/smtpclient/createasync/)(string, string, IAsyncTokenProvider, int, SecurityOptions, CancellationToken) | Создает новый экземпляр класса `SmtpClient` |

## События

| Имя | Описание |
| --- | --- |
| event [BindIPEndPoint](../../aspose.email.clients/emailclient/bindipendpoint/) | Связывает сокет с локальной конечной точкой. |
| event [FailedSending](../../aspose.email.clients.smtp/smtpclient/failedsending/) | Добавляет или удаляет подписчика для уведомлений о неудачных операциях отправки в очереди smtp |
| event [OnConnect](../../aspose.email.clients/emailclient/onconnect/) | Событие OnConnect происходит, когда клиент устанавливает соединение. |
| event [SucceededSending](../../aspose.email.clients.smtp/smtpclient/succeededsending/) | Добавляет или удаляет подписчика для уведомлений об успешной отправке почтовых сообщений. Обратите внимание, что уведомления будут вызываться из других потоков, поэтому необходимо реализовать потокобезопасный обработчик событий. Также отметьте, что это событие общедоступно для экземпляра почтового клиента; если клиент работает в режиме многопоточных соединений, сообщения со всех соединений будут обрабатываться через это событие. Поэтому клиенту нужно анализировать в своем коде сообщения из событий, чтобы понять, какое сообщение относится к какой операции. |

## Замечания

Класс `SmtpClient` позволяет отправлять и пересылать электронные сообщения, используя различные настройки. Сообщение может содержать обычный текст или HTML‑тело и поддерживает отправку нескольким получателям.

## Примеры

Этот пример демонстрирует, как создать экземпляр `SmtpClient` для отправки письма с HTML‑текстом.

[C#]

```csharp
// Создайте экземпляр SmtpClient и настройте параметры
var client = new SmtpClient
{
    Host = "mail.server.com",
    Username = "username",
    Password = "password",
    Port = 587,
    SecurityOptions = SecurityOptions.SSLExplicit
};

// Создайте новый экземпляр MailMessage
var eml = new MailMessage
{
    From = "from@domain.com",
    To = "to1@domain.com, to2@domain.com",
    Subject = "New message",
    HtmlBody = @"&lt;!DOCTYPE html&gt;&lt;html&gt;&lt;body&gt;&lt;p&gt;This is a new message created by Aspose.Email.&lt;/p&gt;&lt;/body&gt;&lt;/html&gt;"
};

// Отправьте сообщение с помощью SmtpClient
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

### См. также

* class [EmailClient](../../aspose.email.clients/emailclient/)
* interface [IAsyncSmtpClient](../iasyncsmtpclient/)
* interface [IMailTransferAgent](../imailtransferagent/)
* namespace [Aspose.Email.Clients.Smtp](../../aspose.email.clients.smtp/)
* assembly [Aspose.Email](../../)


