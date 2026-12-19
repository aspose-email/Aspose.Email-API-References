---
title: "EmailClient"
second_title: "Aspose.Email for Java API 参考"
description: "表示使用主机凭据创建服务器连接的客户端。"
type: docs
weight: 170
url: /zh/java/com.aspose.email/emailclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public abstract class EmailClient implements System.IDisposable, Closeable
```

表示使用主机凭据创建服务器连接的客户端。
## 方法

| 方法 | 描述 |
| --- | --- |
| [bindIPEndPoint(BindIPEndPointHandler handler)](#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | 将 Socket 与本地端点关联。 |
| [cancelAsyncOperation(System.IAsyncResult asyncResult)](#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-) | 取消异步操作。 |
| [close()](#close--) |  |
| [connectIPEndPoint(BindIPEndPointHandler handler)](#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | 将 Socket 与远程端点关联。 |
| [createConnection()](#createConnection--) | 为未绑定到线程的操作创建新的独立连接（非默认连接）。 |
| [createConnection(boolean createAsDefaultConnection)](#createConnection-boolean-) | 为操作创建新的（默认或独立）连接。 |
| [dispose()](#dispose--) | 完成与服务器的所有操作。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | 获取或设置访问令牌。 |
| [getCapabilities()](#getCapabilities--) | 获取功能。 |
| [getClass()](#getClass--) |  |
| [getClientCertificates()](#getClientCertificates--) | 包含客户端证书集合 |
| [getConnectionAsgmtMode()](#getConnectionAsgmtMode--) | 获取或设置在多线程环境中定义连接分配模式的值。以下是连接类型：- 主连接是随邮件客户端一起创建和释放的连接，不能手动创建或释放。 |
| [getConnectionCheckupPeriod()](#getConnectionCheckupPeriod--) | 连接检查周期（毫秒）。 |
| [getConnectionState()](#getConnectionState--) | 获取连接的当前状态。 |
| [getConnectionsQuantity()](#getConnectionsQuantity--) | 获取或设置多连接模式下的连接数量 |
| [getCurrentConnection()](#getCurrentConnection--) | 根据 ConnectionAsgmtMode 选项获取当前连接 |
| [getDefaultPort()](#getDefaultPort--) | 获取客户端的默认端口 |
| [getEnableLogger()](#getEnableLogger--) | 获取或设置允许启用/禁用日志记录器的值 |
| [getGreetingTimeout()](#getGreetingTimeout--) | 获取或设置建立连接时使用的问候超时时间。 |
| [getHost()](#getHost--) | 获取或设置主机名。 |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getPassword()](#getPassword--) | 获取或设置密码。 |
| [getPort()](#getPort--) | 获取或设置端口。 |
| [getProxy()](#getProxy--) | 获取或设置客户端的代理 |
| [getSecurityOptions()](#getSecurityOptions--) | 邮件客户端的安全模式 |
| [getSupportedEncryption()](#getSupportedEncryption--) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [getTimeout()](#getTimeout--) | 获取或设置邮件操作的超时时间 |
| [getTokenProvider()](#getTokenProvider--) | 获取或设置用于检索访问令牌的 TokenProvider。 |
| [getUseAuthentication()](#getUseAuthentication--) | 指示是否使用身份验证。 |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | 获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。 |
| [getUseMultiConnection()](#getUseMultiConnection--) | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。 |
| [getUsePipelining()](#getUsePipelining--) | 获取或设置指示是否启用流水线模式的对象。 |
| [getUsername()](#getUsername--) | 获取或设置用户名。 |
| [hashCode()](#hashCode--) |  |
| [noop()](#noop--) | “No operation” 命令 |
| [noop(IConnection connection)](#noop-com.aspose.email.IConnection-) | “No operation” 命令 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | 将日志设置重置为默认值. |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | 获取或设置访问令牌。 |
| [setConnectionAsgmtMode(int value)](#setConnectionAsgmtMode-int-) | 获取或设置在多线程环境中定义连接分配模式的值。以下是连接类型：- 主连接是随邮件客户端一起创建和释放的连接，不能手动创建或释放。 |
| [setConnectionCheckupPeriod(int value)](#setConnectionCheckupPeriod-int-) | 连接检查周期（毫秒）。 |
| [setConnectionsQuantity(int value)](#setConnectionsQuantity-int-) | 获取或设置多连接模式下的连接数量 |
| [setEnableLogger(boolean value)](#setEnableLogger-boolean-) | 获取或设置允许启用/禁用日志记录器的值 |
| [setGreetingTimeout(int value)](#setGreetingTimeout-int-) | 获取或设置建立连接时使用的问候超时时间。 |
| [setHost(String value)](#setHost-java.lang.String-) | 获取或设置主机名。 |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setLogFileName(String value, boolean showDebugLog)](#setLogFileName-java.lang.String-boolean-) | 获取或设置日志文件名 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 获取或设置密码。 |
| [setPort(int value)](#setPort-int-) | 获取或设置端口。 |
| [setProxy(Proxy value)](#setProxy-com.aspose.email.Proxy-) | 获取或设置客户端的代理 |
| [setSecurityOptions(int value)](#setSecurityOptions-int-) | 邮件客户端的安全模式 |
| [setShowCredentialsInLog(boolean value)](#setShowCredentialsInLog-boolean-) | 设置指示是否在日志中显示凭据的值。 |
| [setSocketsLayerVersion2(boolean value)](#setSocketsLayerVersion2-boolean-) | 设置指示是否使用套接字层版本 2 的值。 |
| [setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)](#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-) | 禁用套接字层版本 2 的 SSL 证书验证 |
| [setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)](#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-) | 为套接字层版本 2 设置 SSL 套接字工厂 |
| [setSupportedEncryption(int value)](#setSupportedEncryption-int-) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [setSupportedEncryptionUnsafe(int value)](#setSupportedEncryptionUnsafe-int-) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置邮件操作的超时时间 |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | 获取或设置用于检索访问令牌的 TokenProvider。 |
| [setUseAuthentication(boolean value)](#setUseAuthentication-boolean-) | 指示是否使用身份验证。 |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | 获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。 |
| [setUseMultiConnection(int value)](#setUseMultiConnection-int-) | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。 |
| [setUsePipelining(PipeliningStatus value)](#setUsePipelining-com.aspose.email.PipeliningStatus-) | 获取或设置指示是否启用流水线模式的对象。 |
| [setUsername(String value)](#setUsername-java.lang.String-) | 获取或设置用户名。 |
| [toString()](#toString--) |  |
| [usePasswordQuotes(boolean value)](#usePasswordQuotes-boolean-) | 设置指示在包含特殊字符的登录密码语法中是否使用引号的值。 |
| [validateCredentials()](#validateCredentials--) | 检查凭据是否有效 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


获取或设置访问令牌。

Value: 表示访问令牌的字符串。

**Returns:**
java.lang.String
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


获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。此选项仅用于 NTLM 身份验证！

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
public abstract void noop()
```


“No operation” 命令

### noop(IConnection connection) {#noop-com.aspose.email.IConnection-}
```
public abstract void noop(IConnection connection)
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

### setEnableLogger(boolean value) {#setEnableLogger-boolean-}
```
public final void setEnableLogger(boolean value)
```


获取或设置允许启用/禁用日志记录器的值

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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


获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。此选项仅用于 NTLM 身份验证！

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
public abstract boolean validateCredentials()
```


检查凭据是否有效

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

