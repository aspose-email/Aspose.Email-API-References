---
title: "EmailClient"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет клиент, который создает соединение с сервером, используя учетные данные хоста."
type: docs
weight: 170
url: /ru/java/com.aspose.email/emailclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public abstract class EmailClient implements System.IDisposable, Closeable
```

Представляет клиент, который создает соединение с сервером, используя учетные данные хоста.
## Методы

| Метод | Описание |
| --- | --- |
| [bindIPEndPoint(BindIPEndPointHandler handler)](#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | Связывает сокет с локальной конечной точкой. |
| [cancelAsyncOperation(System.IAsyncResult asyncResult)](#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-) | Отменяет асинхронную операцию. |
| [close()](#close--) |  |
| [connectIPEndPoint(BindIPEndPointHandler handler)](#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | Связывает сокет с удалённой конечной точкой. |
| [createConnection()](#createConnection--) | Создаёт новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). |
| [createConnection(boolean createAsDefaultConnection)](#createConnection-boolean-) | Создаёт новое (по умолчанию или независимое) соединение для операций. |
| [dispose()](#dispose--) | Завершает все операции с сервером. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | Получает или задает токен доступа. |
| [getCapabilities()](#getCapabilities--) | Получает возможности. |
| [getClass()](#getClass--) |  |
| [getClientCertificates()](#getClientCertificates--) | Содержит коллекцию клиентских сертификатов |
| [getConnectionAsgmtMode()](#getConnectionAsgmtMode--) | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. |
| [getConnectionCheckupPeriod()](#getConnectionCheckupPeriod--) | Период проверки соединения в миллисекундах. |
| [getConnectionState()](#getConnectionState--) | Получает текущее состояние соединения. |
| [getConnectionsQuantity()](#getConnectionsQuantity--) | Получает или задает количество соединений в режиме множественного соединения |
| [getCurrentConnection()](#getCurrentConnection--) | Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode |
| [getDefaultPort()](#getDefaultPort--) | Получает порт по умолчанию для клиента |
| [getEnableLogger()](#getEnableLogger--) | Получает или задает значение, позволяющее включать/выключать журналирование |
| [getGreetingTimeout()](#getGreetingTimeout--) | Получает или задает тайм‑аут приветствия, используемый при установлении соединения. |
| [getHost()](#getHost--) | Получает или задает имя хоста. |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getPassword()](#getPassword--) | Получает или задает пароль. |
| [getPort()](#getPort--) | Получает или задает порт. |
| [getProxy()](#getProxy--) | Получает или задает прокси для клиента |
| [getSecurityOptions()](#getSecurityOptions--) | Режим безопасности для почтового клиента |
| [getSupportedEncryption()](#getSupportedEncryption--) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [getTimeout()](#getTimeout--) | Получает или задает тайм‑аут для почтовых операций |
| [getTokenProvider()](#getTokenProvider--) | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| [getUseAuthentication()](#getUseAuthentication--) | Указывает, используется ли аутентификация. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. |
| [getUseMultiConnection()](#getUseMultiConnection--) | Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. |
| [getUsePipelining()](#getUsePipelining--) | Получает или задает объект, указывающий, включен ли режим конвейеризации. |
| [getUsername()](#getUsername--) | Получает или задает имя пользователя. |
| [hashCode()](#hashCode--) |  |
| [noop()](#noop--) | Команда 'No operation' |
| [noop(IConnection connection)](#noop-com.aspose.email.IConnection-) | Команда 'No operation' |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | Получает или задает токен доступа. |
| [setConnectionAsgmtMode(int value)](#setConnectionAsgmtMode-int-) | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. |
| [setConnectionCheckupPeriod(int value)](#setConnectionCheckupPeriod-int-) | Период проверки соединения в миллисекундах. |
| [setConnectionsQuantity(int value)](#setConnectionsQuantity-int-) | Получает или задает количество соединений в режиме множественного соединения |
| [setEnableLogger(boolean value)](#setEnableLogger-boolean-) | Получает или задает значение, позволяющее включать/выключать журналирование |
| [setGreetingTimeout(int value)](#setGreetingTimeout-int-) | Получает или задает тайм‑аут приветствия, используемый при установлении соединения. |
| [setHost(String value)](#setHost-java.lang.String-) | Получает или задает имя хоста. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setLogFileName(String value, boolean showDebugLog)](#setLogFileName-java.lang.String-boolean-) | Получает или задает имя файла журнала. |
| [setPassword(String value)](#setPassword-java.lang.String-) | Получает или задает пароль. |
| [setPort(int value)](#setPort-int-) | Получает или задает порт. |
| [setProxy(Proxy value)](#setProxy-com.aspose.email.Proxy-) | Получает или задает прокси для клиента |
| [setSecurityOptions(int value)](#setSecurityOptions-int-) | Режим безопасности для почтового клиента |
| [setShowCredentialsInLog(boolean value)](#setShowCredentialsInLog-boolean-) | Устанавливает значение, указывающее, должны ли учётные данные отображаться в журнале. |
| [setSocketsLayerVersion2(boolean value)](#setSocketsLayerVersion2-boolean-) | Устанавливает значение, указывающее, используется ли версия 2 протокола Sockets Layer. |
| [setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)](#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-) | Отключить проверку SSL‑сертификата для версии 2 протокола Sockets Layer |
| [setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)](#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-) | Установить SSL Socket Factory для версии 2 протокола Sockets Layer |
| [setSupportedEncryption(int value)](#setSupportedEncryption-int-) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [setSupportedEncryptionUnsafe(int value)](#setSupportedEncryptionUnsafe-int-) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает тайм‑аут для почтовых операций |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| [setUseAuthentication(boolean value)](#setUseAuthentication-boolean-) | Указывает, используется ли аутентификация. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. |
| [setUseMultiConnection(int value)](#setUseMultiConnection-int-) | Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. |
| [setUsePipelining(PipeliningStatus value)](#setUsePipelining-com.aspose.email.PipeliningStatus-) | Получает или задает объект, указывающий, включен ли режим конвейеризации. |
| [setUsername(String value)](#setUsername-java.lang.String-) | Получает или задает имя пользователя. |
| [toString()](#toString--) |  |
| [usePasswordQuotes(boolean value)](#usePasswordQuotes-boolean-) | Устанавливает значение, указывающее, следует ли использовать кавычки в синтаксисе пароля при входе с особыми символами. |
| [validateCredentials()](#validateCredentials--) | Проверяет, действительны ли учётные данные |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### bindIPEndPoint(BindIPEndPointHandler handler) {#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void bindIPEndPoint(BindIPEndPointHandler handler)
```


Связывает сокет с локальной конечной точкой.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### cancelAsyncOperation(System.IAsyncResult asyncResult) {#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-}
```
public final void cancelAsyncOperation(System.IAsyncResult asyncResult)
```


Отменяет асинхронную операцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Определяет асинхронную операцию для отмены. |

### close() {#close--}
```
public void close()
```




### connectIPEndPoint(BindIPEndPointHandler handler) {#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void connectIPEndPoint(BindIPEndPointHandler handler)
```


Связывает сокет с удалённой конечной точкой.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### createConnection() {#createConnection--}
```
public IConnection createConnection()
```


Создаёт новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). Вызов этого метода аналогичен вызову CreateConnection(createAsDefaultConnection = false). Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### createConnection(boolean createAsDefaultConnection) {#createConnection-boolean-}
```
public IConnection createConnection(boolean createAsDefaultConnection)
```


Создаёт новое (по умолчанию или независимое) соединение для операций. Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| createAsDefaultConnection | boolean | Указывает, должно ли соединение быть создано как соединение по умолчанию для текущего потока. |

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### dispose() {#dispose--}
```
public void dispose()
```


Завершает все операции с сервером.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


Получает или задает токен доступа.

Значение: Строка, представляющая токен доступа.

**Returns:**
java.lang.String
### getCapabilities() {#getCapabilities--}
```
public String[] getCapabilities()
```


Получает возможности.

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


Содержит коллекцию клиентских сертификатов

**Returns:**
com.aspose.ms.System.Security.Cryptography.X509Certificates.X509CertificateCollection
### getConnectionAsgmtMode() {#getConnectionAsgmtMode--}
```
public int getConnectionAsgmtMode()
```


Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. - Соединение по умолчанию — это соединение, являющееся соединением по умолчанию для некоторого потока. Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение. На один поток может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection(createAsDefaultConnection = true). Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение. - Независимые соединения — это соединения, не связанные с потоками. Они могут быть созданы вручную и должны использоваться явно в качестве параметра метода. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection() или EmailClient.CreateConnection(createAsDefaultConnection = false). Существуют следующие типы распределения соединений: - ConnectionAsgmtType.UseMainOrDefault Этот режим используется по умолчанию в почтовых клиентах. Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было передано явно в качестве параметра метода. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection. Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, который выполняется в потоке. - ConnectionAsgmtType.UseMain Почтовый клиент использует основное соединение для всех операций из нескольких потоков. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь не может создавать соединения по умолчанию. Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. - ConnectionAsgmtType.UseDefault Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение в этом режиме не используется. Если соединение по умолчанию не было создано для некоторого потока (при первом вызове метода почтового клиента), почтовый клиент создаёт соединение по умолчанию неявно для потока перед выполнением первой операции. Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, так как они создаются автоматически. Когда соединение по умолчанию для потока создаётся, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, который выполняется в потоке.

**Returns:**
int
### getConnectionCheckupPeriod() {#getConnectionCheckupPeriod--}
```
public int getConnectionCheckupPeriod()
```


Период проверки соединения в миллисекундах. Значение по умолчанию — 5 мин.

**Returns:**
int
### getConnectionState() {#getConnectionState--}
```
public final int getConnectionState()
```


Получает текущее состояние соединения.

**Returns:**
int
### getConnectionsQuantity() {#getConnectionsQuantity--}
```
public int getConnectionsQuantity()
```


Получает или задает количество соединений в режиме множественного соединения

**Returns:**
int
### getCurrentConnection() {#getCurrentConnection--}
```
public IConnection getCurrentConnection()
```


Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getDefaultPort() {#getDefaultPort--}
```
public int getDefaultPort()
```


Получает порт по умолчанию для клиента

**Returns:**
int
### getEnableLogger() {#getEnableLogger--}
```
public final boolean getEnableLogger()
```


Получает или задает значение, позволяющее включать/выключать журналирование

**Returns:**
boolean
### getGreetingTimeout() {#getGreetingTimeout--}
```
public final int getGreetingTimeout()
```


Получает или задает тайм‑аут приветствия, используемый при установке соединения. Обратите внимание, тайм‑аут приветствия не может быть бесконечным. Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователи должны использовать свойство EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)). Значения этого свойства должны иметь длительные интервалы, чтобы не препятствовать длительным операциям. Однако в некоторых случаях, если EmailClient будет использовать только свойство Timeout, установка соединения может занять много времени. Например, почтовый клиент может использовать автоматический режим установления соединения. В этом режиме клиент последовательно перебирает все возможные параметры соединения, пока соединение не будет установлено. Серверы SMTP, IMAP и POP3 при корректном установлении соединения отправляют клиенту строку приветствия. Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. Если режим соединения не совпадает (например, сервер ожидает неявное SSL‑соединение, а клиент пытается установить незащищённое или явное SSL‑соединение), сервер не отправит строку приветствия. В этом случае пользователь будет ждать долго, пока тайм‑аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм‑аут для строки приветствия и сократить время автоматического установления соединения.

Значение: тайм‑аут приветствия в миллисекундах

**Returns:**
int
### getHost() {#getHost--}
```
public String getHost()
```


Получает или задает имя хоста.

Значение: имя хоста.

**Returns:**
java.lang.String
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getPassword() {#getPassword--}
```
public String getPassword()
```


Получает или задает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент.

Значение: строка, представляющая пароль.

**Returns:**
java.lang.String
### getPort() {#getPort--}
```
public int getPort()
```


Получает или задает порт.

Значение: номер порта.

**Returns:**
int
### getProxy() {#getProxy--}
```
public Proxy getProxy()
```


Получает или задает прокси для клиента

**Returns:**
[Proxy](../../com.aspose.email/proxy)
### getSecurityOptions() {#getSecurityOptions--}
```
public int getSecurityOptions()
```


Режим безопасности для почтового клиента

**Returns:**
int
### getSupportedEncryption() {#getSupportedEncryption--}
```
public int getSupportedEncryption()
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .NET Framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ ФРЕЙМВОРКА, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) для получения более подробной информации. Используйте метод \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int), если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls | Tls11 | Tls12 | Tls13 (если ваша текущая версия .NET Framework поддерживает эти версии TLS).

**Returns:**
int
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


Получает или задает тайм‑аут для почтовых операций

Значение: тайм‑аут в миллисекундах

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public final ITokenProvider getTokenProvider()
```


Получает или задает TokenProvider, позволяющий получать токен доступа.

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### getUseAuthentication() {#getUseAuthentication--}
```
public boolean getUseAuthentication()
```


Указывает, используется ли аутентификация.

**Returns:**
boolean
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Returns:**
boolean
### getUseDefaultCredentials() {#getUseDefaultCredentials--}
```
public boolean getUseDefaultCredentials()
```


Получает или задает логическое значение, контролирующее, отправляются ли DefaultCredentials с запросами. Эта опция используется ТОЛЬКО с NTLM‑аутентификацией!

**Returns:**
boolean
### getUseMultiConnection() {#getUseMultiConnection--}
```
public int getUseMultiConnection()
```


Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности.

**Returns:**
int
### getUsePipelining() {#getUsePipelining--}
```
public PipeliningStatus getUsePipelining()
```


Получает или задает объект, указывающий, включен ли режим конвейеризации.

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus)
### getUsername() {#getUsername--}
```
public String getUsername()
```


Получает или задает имя пользователя.

Значение: строка имени пользователя.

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
public abstract void noop()
```


Команда 'No operation'

### noop(IConnection connection) {#noop-com.aspose.email.IConnection-}
```
public abstract void noop(IConnection connection)
```


Команда 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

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


Сбрасывает настройки журналирования к значениям по умолчанию.

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public void setAccessToken(String value)
```


Получает или задает токен доступа.

Значение: Строка, представляющая токен доступа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setConnectionAsgmtMode(int value) {#setConnectionAsgmtMode-int-}
```
public void setConnectionAsgmtMode(int value)
```


Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. - Соединение по умолчанию — это соединение, являющееся соединением по умолчанию для некоторого потока. Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение. На один поток может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection(createAsDefaultConnection = true). Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение. - Независимые соединения — это соединения, не связанные с потоками. Они могут быть созданы вручную и должны использоваться явно в качестве параметра метода. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection() или EmailClient.CreateConnection(createAsDefaultConnection = false). Существуют следующие типы распределения соединений: - ConnectionAsgmtType.UseMainOrDefault Этот режим используется по умолчанию в почтовых клиентах. Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было передано явно в качестве параметра метода. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection. Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, который выполняется в потоке. - ConnectionAsgmtType.UseMain Почтовый клиент использует основное соединение для всех операций из нескольких потоков. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь не может создавать соединения по умолчанию. Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. - ConnectionAsgmtType.UseDefault Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение в этом режиме не используется. Если соединение по умолчанию не было создано для некоторого потока (при первом вызове метода почтового клиента), почтовый клиент создаёт соединение по умолчанию неявно для потока перед выполнением первой операции. Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, так как они создаются автоматически. Когда соединение по умолчанию для потока создаётся, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, который выполняется в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setConnectionCheckupPeriod(int value) {#setConnectionCheckupPeriod-int-}
```
public void setConnectionCheckupPeriod(int value)
```


Период проверки соединения в миллисекундах. Значение по умолчанию — 5 мин.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setConnectionsQuantity(int value) {#setConnectionsQuantity-int-}
```
public void setConnectionsQuantity(int value)
```


Получает или задает количество соединений в режиме множественного соединения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setEnableLogger(boolean value) {#setEnableLogger-boolean-}
```
public final void setEnableLogger(boolean value)
```


Получает или задает значение, позволяющее включать/выключать журналирование

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setGreetingTimeout(int value) {#setGreetingTimeout-int-}
```
public final void setGreetingTimeout(int value)
```


Получает или задает тайм‑аут приветствия, используемый при установке соединения. Обратите внимание, тайм‑аут приветствия не может быть бесконечным. Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователи должны использовать свойство EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)). Значения этого свойства должны иметь длительные интервалы, чтобы не препятствовать длительным операциям. Однако в некоторых случаях, если EmailClient будет использовать только свойство Timeout, установка соединения может занять много времени. Например, почтовый клиент может использовать автоматический режим установления соединения. В этом режиме клиент последовательно перебирает все возможные параметры соединения, пока соединение не будет установлено. Серверы SMTP, IMAP и POP3 при корректном установлении соединения отправляют клиенту строку приветствия. Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. Если режим соединения не совпадает (например, сервер ожидает неявное SSL‑соединение, а клиент пытается установить незащищённое или явное SSL‑соединение), сервер не отправит строку приветствия. В этом случае пользователь будет ждать долго, пока тайм‑аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм‑аут для строки приветствия и сократить время автоматического установления соединения.

Значение: тайм‑аут приветствия в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setHost(String value) {#setHost-java.lang.String-}
```
public void setHost(String value)
```


Получает или задает имя хоста.

Значение: имя хоста.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала |

### setLogFileName(String value, boolean showDebugLog) {#setLogFileName-java.lang.String-boolean-}
```
public final void setLogFileName(String value, boolean showDebugLog)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала |
| showDebugLog | boolean | Указывает, следует ли показывать журнал отладки |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```


Получает или задает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент.

Значение: строка, представляющая пароль.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPort(int value) {#setPort-int-}
```
public void setPort(int value)
```


Получает или задает порт.

Значение: номер порта.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setProxy(Proxy value) {#setProxy-com.aspose.email.Proxy-}
```
public void setProxy(Proxy value)
```


Получает или задает прокси для клиента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Proxy](../../com.aspose.email/proxy) |  |

### setSecurityOptions(int value) {#setSecurityOptions-int-}
```
public void setSecurityOptions(int value)
```


Режим безопасности для почтового клиента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setShowCredentialsInLog(boolean value) {#setShowCredentialsInLog-boolean-}
```
public static void setShowCredentialsInLog(boolean value)
```


Задаёт значение, указывающее, должны ли учётные данные отображаться в журнале. По умолчанию — False.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | True, если учётные данные должны отображаться в журнале. |

### setSocketsLayerVersion2(boolean value) {#setSocketsLayerVersion2-boolean-}
```
public static void setSocketsLayerVersion2(boolean value)
```


Задаёт значение, указывающее, используется ли версия 2 протокола Sockets Layer. По умолчанию используется версия 2 Sockets Layer.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Ложно, если следует использовать Sockets Layer версии 1. |

### setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value) {#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-}
```
public static void setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)
```


Отключить проверку SSL‑сертификата для версии 2 протокола Sockets Layer

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value) {#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-}
```
public static void setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)
```


Установить SSL Socket Factory для версии 2 протокола Sockets Layer

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | javax.net.ssl.SSLSocketFactory |  |

### setSupportedEncryption(int value) {#setSupportedEncryption-int-}
```
public void setSupportedEncryption(int value)
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .NET Framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ ФРЕЙМВОРКА, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) для получения более подробной информации. Используйте метод \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int), если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls | Tls11 | Tls12 | Tls13 (если ваша текущая версия .NET Framework поддерживает эти версии TLS).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSupportedEncryptionUnsafe(int value) {#setSupportedEncryptionUnsafe-int-}
```
public final void setSupportedEncryptionUnsafe(int value)
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. Этот метод небезопасен и устанавливает протоколы шифрования без каких-либо проверок совместимости. Используйте свойство SupportedEncryption (\#getSupportedEncryption.getSupportedEncryption/\#setSupportedEncryption(int).setSupportedEncryption(int)) для безопасного задания только тех протоколов, которые точно поддерживаются фреймворком. Обратите внимание, что если ваш текущий фреймворк не поддерживает этот уровень безопасности, при попытке установить соединение с сервером будет выброшено исключение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


Получает или задает тайм‑аут для почтовых операций

Значение: тайм‑аут в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public final void setTokenProvider(ITokenProvider value)
```


Получает или задает TokenProvider, позволяющий получать токен доступа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

### setUseAuthentication(boolean value) {#setUseAuthentication-boolean-}
```
public void setUseAuthentication(boolean value)
```


Указывает, используется ли аутентификация.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseDefaultCredentials(boolean value) {#setUseDefaultCredentials-boolean-}
```
public void setUseDefaultCredentials(boolean value)
```


Получает или задает логическое значение, контролирующее, отправляются ли DefaultCredentials с запросами. Эта опция используется ТОЛЬКО с NTLM‑аутентификацией!

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseMultiConnection(int value) {#setUseMultiConnection-int-}
```
public void setUseMultiConnection(int value)
```


Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUsePipelining(PipeliningStatus value) {#setUsePipelining-com.aspose.email.PipeliningStatus-}
```
public void setUsePipelining(PipeliningStatus value)
```


Получает или задает объект, указывающий, включен ли режим конвейеризации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |  |

### setUsername(String value) {#setUsername-java.lang.String-}
```
public void setUsername(String value)
```


Получает или задает имя пользователя.

Значение: строка имени пользователя.

**Parameters:**
| Параметр | Тип | Описание |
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


Устанавливает значение, указывающее, следует ли использовать кавычки в синтаксисе пароля при входе с особыми символами. По умолчанию — True.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Ложно, если кавычки не должны использоваться в синтаксисе пароля при входе. |

### validateCredentials() {#validateCredentials--}
```
public abstract boolean validateCredentials()
```


Проверяет, действительны ли учётные данные

**Returns:**
boolean - True, если аутентификация прошла успешно, иначе false.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

