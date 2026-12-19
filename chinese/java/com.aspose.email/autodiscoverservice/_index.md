---
title: "AutodiscoverService"
second_title: "Aspose.Email for Java API 参考"
description: "表示与 Exchange Autodiscover 服务的绑定。"
type: docs
weight: 75
url: /zh/java/com.aspose.email/autodiscoverservice/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AutodiscoverServiceBase](../../com.aspose.email/autodiscoverservicebase)
```
public final class AutodiscoverService extends AutodiscoverServiceBase
```

表示与 Exchange Autodiscover 服务的绑定。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [AutodiscoverService()](#AutodiscoverService--) | 初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。 |
| [AutodiscoverService(Integer requestedServerVersion)](#AutodiscoverService-java.lang.Integer-) | 初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。 |
| [AutodiscoverService(String domain)](#AutodiscoverService-java.lang.String-) | 初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。 |
| [AutodiscoverService(String domain, Integer requestedServerVersion)](#AutodiscoverService-java.lang.String-java.lang.Integer-) | 初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。 |
| [AutodiscoverService(URI url)](#AutodiscoverService-java.net.URI-) | 初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。 |
| [AutodiscoverService(URI url, Integer requestedServerVersion)](#AutodiscoverService-java.net.URI-java.lang.Integer-) | 初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [OnSerializeCustomSoapHeaders](#OnSerializeCustomSoapHeaders) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAcceptGzipEncoding()](#getAcceptGzipEncoding--) | 获取或设置一个值，指示是否应接受 GZip 压缩编码。 |
| [getClass()](#getClass--) |  |
| [getClientRequestId()](#getClientRequestId--) | 获取或设置请求的请求 ID。 |
| [getConnectionGroupName()](#getConnectionGroupName--) | 获取或设置请求的连接组名称。 |
| [getCredentials()](#getCredentials--) | 获取或设置用于 Exchange Web Services 身份验证的凭据。 |
| [getDomain()](#getDomain--) | 获取或设置此服务绑定的域。 |
| [getEnableScpLookup()](#getEnableScpLookup--) | 获取或设置一个值，指示 AutodiscoverService 在确定 Autodiscover 服务 URL 时是否应执行 SCP（ServiceConnectionPoint）记录查找。 |
| [getHttpHeaders()](#getHttpHeaders--) | 获取将在每个对 EWS 的请求中发送的 HTTP 标头集合。 |
| [getHttpResponseHeaders()](#getHttpResponseHeaders--) | 获取上一次响应中的 HTTP 标头集合。 |
| [getKeepAlive()](#getKeepAlive--) | 获取或设置对互联网资源的请求是否应包含值为 Keep-alive 的 Connection HTTP 标头。 |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getPreAuthenticate()](#getPreAuthenticate--) | 获取或设置一个值，指示是否应执行 HTTP 预身份验证。 |
| [getRedirectionUrlValidationCallback()](#getRedirectionUrlValidationCallback--) | 获取或设置重定向 URL 验证回调。 |
| [getRequestedServerVersion()](#getRequestedServerVersion--) | 获取请求的服务器版本。 |
| [getReturnClientRequestId()](#getReturnClientRequestId--) | 获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。 |
| [getSendClientLatencies()](#getSendClientLatencies--) | 获取或设置一个值，指示是否将客户端延迟信息推送到服务器。 |
| [getServerInfo()](#getServerInfo--) | 获取与处理上一次请求的服务器相关的信息。 |
| [getTimeout()](#getTimeout--) | 获取或设置发送 HTTP 请求和接收 HTTP 响应时使用的超时时间（毫秒）。 |
| [getUrl()](#getUrl--) | 获取或设置此服务绑定的 URL。 |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | 获取或设置一个值，指示是否应使用当前登录 Windows 的用户凭据来对 Exchange Web Services 进行身份验证。 |
| [getUserAgent()](#getUserAgent--) | 获取或设置用户代理。 |
| [getUserSettings(String userSmtpAddress, Integer[] userSettingNames)](#getUserSettings-java.lang.String-java.lang.Integer...-) | 检索单个 SMTP 地址的指定设置。 |
| [getUsersSettings(System.Collections.Generic.IGenericEnumerable<String> userSmtpAddresses, Integer[] userSettingNames)](#getUsersSettings-com.aspose.ms.System.Collections.Generic.IGenericEnumerable-java.lang.String--java.lang.Integer...-) | 检索一组用户的指定设置。 |
| [getWebProxy()](#getWebProxy--) | 获取或设置发送请求到 EWS 时应使用的 Web 代理。 |
| [hashCode()](#hashCode--) |  |
| [isExternal()](#isExternal--) | 获取一个值，指示 URL 所指向的 Autodiscover 服务是内部（企业网络内部）还是外部（企业网络外部）。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAcceptGzipEncoding(boolean value)](#setAcceptGzipEncoding-boolean-) | 获取或设置一个值，指示是否应接受 GZip 压缩编码。 |
| [setClientRequestId(String value)](#setClientRequestId-java.lang.String-) | 获取或设置请求的请求 ID。 |
| [setConnectionGroupName(String value)](#setConnectionGroupName-java.lang.String-) | 获取或设置请求的连接组名称。 |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | 获取或设置用于 Exchange Web Services 身份验证的凭据。 |
| [setDomain(String value)](#setDomain-java.lang.String-) | 获取或设置此服务绑定的域。 |
| [setEnableScpLookup(boolean value)](#setEnableScpLookup-boolean-) | 获取或设置一个值，指示 AutodiscoverService 在确定 Autodiscover 服务 URL 时是否应执行 SCP（ServiceConnectionPoint）记录查找。 |
| [setKeepAlive(boolean value)](#setKeepAlive-boolean-) | 获取或设置对互联网资源的请求是否应包含值为 Keep-alive 的 Connection HTTP 标头。 |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setPreAuthenticate(boolean value)](#setPreAuthenticate-boolean-) | 获取或设置一个值，指示是否应执行 HTTP 预身份验证。 |
| [setRedirectionUrlValidationCallback(AutodiscoverRedirectionUrlValidationCallback value)](#setRedirectionUrlValidationCallback-com.aspose.email.AutodiscoverRedirectionUrlValidationCallback-) | 获取或设置重定向 URL 验证回调。 |
| [setReturnClientRequestId(boolean value)](#setReturnClientRequestId-boolean-) | 获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。 |
| [setSendClientLatencies(boolean value)](#setSendClientLatencies-boolean-) | 获取或设置一个值，指示是否将客户端延迟信息推送到服务器。 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置发送 HTTP 请求和接收 HTTP 响应时使用的超时时间（毫秒）。 |
| [setUrl(URI value)](#setUrl-java.net.URI-) | 获取或设置此服务绑定的 URL。 |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | 获取或设置一个值，指示是否应使用当前登录 Windows 的用户凭据来对 Exchange Web Services 进行身份验证。 |
| [setUserAgent(String value)](#setUserAgent-java.lang.String-) | 获取或设置用户代理。 |
| [setWebProxy(System.Net.IWebProxy value)](#setWebProxy-com.aspose.ms.System.Net.IWebProxy-) | 获取或设置发送请求到 EWS 时应使用的 Web 代理。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AutodiscoverService() {#AutodiscoverService--}
```
public AutodiscoverService()
```


初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。

### AutodiscoverService(Integer requestedServerVersion) {#AutodiscoverService-java.lang.Integer-}
```
public AutodiscoverService(Integer requestedServerVersion)
```


初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| requestedServerVersion | java.lang.Integer | 请求的服务器版本。 |

### AutodiscoverService(String domain) {#AutodiscoverService-java.lang.String-}
```
public AutodiscoverService(String domain)
```


初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 域 | java.lang.String | 用于确定服务 URL 的域。 |

### AutodiscoverService(String domain, Integer requestedServerVersion) {#AutodiscoverService-java.lang.String-java.lang.Integer-}
```
public AutodiscoverService(String domain, Integer requestedServerVersion)
```


初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 域 | java.lang.String | 用于确定服务 URL 的域。 |
| requestedServerVersion | java.lang.Integer | 请求的服务器版本。 |

### AutodiscoverService(URI url) {#AutodiscoverService-java.net.URI-}
```
public AutodiscoverService(URI url)
```


初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| url | java.net.URI | 服务的 URL。 |

### AutodiscoverService(URI url, Integer requestedServerVersion) {#AutodiscoverService-java.net.URI-java.lang.Integer-}
```
public AutodiscoverService(URI url, Integer requestedServerVersion)
```


初始化 [AutodiscoverService](../../com.aspose.email/autodiscoverservice) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| url | java.net.URI | 服务的 URL。 |
| requestedServerVersion | java.lang.Integer | 请求的服务器版本。 |

### OnSerializeCustomSoapHeaders {#OnSerializeCustomSoapHeaders}
```
public final Event<AutodiscoverServiceBase.CustomXmlSerializationDelegate> OnSerializeCustomSoapHeaders
```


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
### getAcceptGzipEncoding() {#getAcceptGzipEncoding--}
```
public final boolean getAcceptGzipEncoding()
```


获取或设置一个值，指示是否应接受 GZip 压缩编码。

--------------------

此值将告知服务器客户端能够处理 GZip 压缩编码。只有在服务器已配置为如此时，才会发送 Gzip 压缩内容。

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientRequestId() {#getClientRequestId--}
```
public final String getClientRequestId()
```


获取或设置请求的请求 ID。

**Returns:**
java.lang.String
### getConnectionGroupName() {#getConnectionGroupName--}
```
public final String getConnectionGroupName()
```


获取或设置请求的连接组名称。

**Returns:**
java.lang.String
### getCredentials() {#getCredentials--}
```
public final System.Net.ICredentials getCredentials()
```


获取或设置用于对 Exchange Web Services 进行身份验证的凭据。设置 Credentials 属性会自动将 UseDefaultCredentials 设置为 false。

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getDomain() {#getDomain--}
```
public final String getDomain()
```


获取或设置此服务绑定的域。当设置此属性时，域名将用于自动确定 Autodiscover 服务的 URL。

**Returns:**
java.lang.String
### getEnableScpLookup() {#getEnableScpLookup--}
```
public final boolean getEnableScpLookup()
```


获取或设置一个值，指示 AutodiscoverService 在确定 Autodiscover 服务 URL 时是否应执行 SCP（ServiceConnectionPoint）记录查找。

**Returns:**
boolean
### getHttpHeaders() {#getHttpHeaders--}
```
public final System.Collections.Generic.IGenericDictionary<String,String> getHttpHeaders()
```


获取将在每个对 EWS 的请求中发送的 HTTP 标头集合。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.String,java.lang.String>
### getHttpResponseHeaders() {#getHttpResponseHeaders--}
```
public final System.Collections.Generic.IGenericDictionary<String,String> getHttpResponseHeaders()
```


获取上一次响应中的 HTTP 标头集合。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.String,java.lang.String>
### getKeepAlive() {#getKeepAlive--}
```
public final boolean getKeepAlive()
```


获取或设置对互联网资源的请求是否应包含值为 Keep-alive 的 Connection HTTP 标头。

**Returns:**
boolean
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


获取或设置日志文件名

**Returns:**
java.lang.String
### getPreAuthenticate() {#getPreAuthenticate--}
```
public final boolean getPreAuthenticate()
```


获取或设置一个值，指示是否应执行 HTTP 预身份验证。

**Returns:**
boolean
### getRedirectionUrlValidationCallback() {#getRedirectionUrlValidationCallback--}
```
public final AutodiscoverRedirectionUrlValidationCallback getRedirectionUrlValidationCallback()
```


获取或设置重定向 URL 验证回调。

值：重定向 URL 验证回调。

**Returns:**
[AutodiscoverRedirectionUrlValidationCallback](../../com.aspose.email/autodiscoverredirectionurlvalidationcallback)
### getRequestedServerVersion() {#getRequestedServerVersion--}
```
public final int getRequestedServerVersion()
```


获取请求的服务器版本。

值：请求的服务器版本。

**Returns:**
int
### getReturnClientRequestId() {#getReturnClientRequestId--}
```
public final boolean getReturnClientRequestId()
```


获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。

**Returns:**
boolean
### getSendClientLatencies() {#getSendClientLatencies--}
```
public final boolean getSendClientLatencies()
```


获取或设置一个值，指示是否将客户端延迟信息推送到服务器。

**Returns:**
boolean
### getServerInfo() {#getServerInfo--}
```
public final ServerVersionInfo getServerInfo()
```


获取与处理上一次请求的服务器相关的信息。如果没有处理任何请求，则为 null。

**Returns:**
com.microsoft.schemas.exchange.services._2006.types.ServerVersionInfo
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


获取或设置发送 HTTP 请求和接收 HTTP 响应时使用的超时时间（毫秒）。默认值为 100000。

**Returns:**
int
### getUrl() {#getUrl--}
```
public final URI getUrl()
```


获取或设置此服务绑定的 URL。

**Returns:**
java.net.URI
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Returns:**
boolean
### getUseDefaultCredentials() {#getUseDefaultCredentials--}
```
public final boolean getUseDefaultCredentials()
```


获取或设置一个值，指示是否应使用当前登录 Windows 的用户凭据来对 Exchange Web Services 进行身份验证。将 UseDefaultCredentials 设置为 true 会自动将 Credentials 属性设为 null。

**Returns:**
boolean
### getUserAgent() {#getUserAgent--}
```
public final String getUserAgent()
```


获取或设置用户代理。

值：用户代理。

**Returns:**
java.lang.String
### getUserSettings(String userSmtpAddress, Integer[] userSettingNames) {#getUserSettings-java.lang.String-java.lang.Integer...-}
```
public final GetUserSettingsResponse getUserSettings(String userSmtpAddress, Integer[] userSettingNames)
```


检索单个 SMTP 地址的指定设置。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userSmtpAddress | java.lang.String | 用户的 SMTP 地址。 |
|  | userSettingNames | java.lang.Integer[] | 用户设置名称。 |

--------------------

此方法将运行完整的 Autodiscover \"discovery\" 算法，并将遵循地址和 URL 重定向。 |

**Returns:**
[GetUserSettingsResponse](../../com.aspose.email/getusersettingsresponse) - A UserResponse object containing the requested settings for the specified user.
### getUsersSettings(System.Collections.Generic.IGenericEnumerable<String> userSmtpAddresses, Integer[] userSettingNames) {#getUsersSettings-com.aspose.ms.System.Collections.Generic.IGenericEnumerable-java.lang.String--java.lang.Integer...-}
```
public final GetUserSettingsResponseCollection getUsersSettings(System.Collections.Generic.IGenericEnumerable<String> userSmtpAddresses, Integer[] userSettingNames)
```


检索一组用户的指定设置。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userSmtpAddresses | com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> | 用户的 SMTP 地址。 |
| userSettingNames | java.lang.Integer[] | 用户设置名称。 |

**Returns:**
[GetUserSettingsResponseCollection](../../com.aspose.email/getusersettingsresponsecollection) - A GetUserSettingsResponseCollection object containing the responses for each individual user.
### getWebProxy() {#getWebProxy--}
```
public final System.Net.IWebProxy getWebProxy()
```


获取或设置发送请求到 EWS 时应使用的 Web 代理。将此属性设为 null 可使用默认的 Web 代理。

**Returns:**
com.aspose.ms.System.Net.IWebProxy
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isExternal() {#isExternal--}
```
public final Boolean isExternal()
```


获取一个值，指示 URL 所指向的 Autodiscover 服务是内部（企业网络内部）还是外部（企业网络外部）。

--------------------

在以下情况下 IsExternal 为 null：- 此实例已使用域名创建且未调用任何方法，- 此实例已使用 URL 创建。

**Returns:**
java.lang.Boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAcceptGzipEncoding(boolean value) {#setAcceptGzipEncoding-boolean-}
```
public final void setAcceptGzipEncoding(boolean value)
```


获取或设置一个值，指示是否应接受 GZip 压缩编码。

--------------------

此值将告知服务器客户端能够处理 GZip 压缩编码。只有在服务器已配置为如此时，才会发送 Gzip 压缩内容。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setClientRequestId(String value) {#setClientRequestId-java.lang.String-}
```
public final void setClientRequestId(String value)
```


获取或设置请求的请求 ID。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setConnectionGroupName(String value) {#setConnectionGroupName-java.lang.String-}
```
public final void setConnectionGroupName(String value)
```


获取或设置请求的连接组名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public final void setCredentials(System.Net.ICredentials value)
```


获取或设置用于对 Exchange Web Services 进行身份验证的凭据。设置 Credentials 属性会自动将 UseDefaultCredentials 设置为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setDomain(String value) {#setDomain-java.lang.String-}
```
public final void setDomain(String value)
```


获取或设置此服务绑定的域。当设置此属性时，域名将用于自动确定 Autodiscover 服务的 URL。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setEnableScpLookup(boolean value) {#setEnableScpLookup-boolean-}
```
public final void setEnableScpLookup(boolean value)
```


获取或设置一个值，指示 AutodiscoverService 在确定 Autodiscover 服务 URL 时是否应执行 SCP（ServiceConnectionPoint）记录查找。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setKeepAlive(boolean value) {#setKeepAlive-boolean-}
```
public final void setKeepAlive(boolean value)
```


获取或设置对互联网资源的请求是否应包含值为 Keep-alive 的 Connection HTTP 标头。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPreAuthenticate(boolean value) {#setPreAuthenticate-boolean-}
```
public final void setPreAuthenticate(boolean value)
```


获取或设置一个值，指示是否应执行 HTTP 预身份验证。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setRedirectionUrlValidationCallback(AutodiscoverRedirectionUrlValidationCallback value) {#setRedirectionUrlValidationCallback-com.aspose.email.AutodiscoverRedirectionUrlValidationCallback-}
```
public final void setRedirectionUrlValidationCallback(AutodiscoverRedirectionUrlValidationCallback value)
```


获取或设置重定向 URL 验证回调。

值：重定向 URL 验证回调。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [AutodiscoverRedirectionUrlValidationCallback](../../com.aspose.email/autodiscoverredirectionurlvalidationcallback) |  |

### setReturnClientRequestId(boolean value) {#setReturnClientRequestId-boolean-}
```
public final void setReturnClientRequestId(boolean value)
```


获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setSendClientLatencies(boolean value) {#setSendClientLatencies-boolean-}
```
public final void setSendClientLatencies(boolean value)
```


获取或设置一个值，指示是否将客户端延迟信息推送到服务器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


获取或设置发送 HTTP 请求和接收 HTTP 响应时使用的超时时间（毫秒）。默认值为 100000。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setUrl(URI value) {#setUrl-java.net.URI-}
```
public final void setUrl(URI value)
```


获取或设置此服务绑定的 URL。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.net.URI |  |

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
public final void setUseDefaultCredentials(boolean value)
```


获取或设置一个值，指示是否应使用当前登录 Windows 的用户凭据来对 Exchange Web Services 进行身份验证。将 UseDefaultCredentials 设置为 true 会自动将 Credentials 属性设为 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUserAgent(String value) {#setUserAgent-java.lang.String-}
```
public final void setUserAgent(String value)
```


获取或设置用户代理。

值：用户代理。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setWebProxy(System.Net.IWebProxy value) {#setWebProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public final void setWebProxy(System.Net.IWebProxy value)
```


获取或设置发送请求到 EWS 时应使用的 Web 代理。将此属性设为 null 可使用默认的 Web 代理。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

