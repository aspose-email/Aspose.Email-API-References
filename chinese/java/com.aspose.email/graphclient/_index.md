---
title: "GraphClient"
second_title: "Aspose.Email for Java API 参考"
description: "通过使用 REST API 提供对 MS Exchange Server Office365 的访问。"
type: docs
weight: 286
url: /zh/java/com.aspose.email/graphclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public abstract class GraphClient implements System.IDisposable, Closeable
```

通过使用 REST API 提供对 MS Exchange Server（Office365）的访问。
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getClient(IMultipleServicesTokenProvider tokenProvider)](#getClient-com.aspose.email.IMultipleServicesTokenProvider-) | 初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类 |
| [getClient(IMultipleServicesTokenProvider tokenProvider, String tenantId)](#getClient-com.aspose.email.IMultipleServicesTokenProvider-java.lang.String-) | 初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类 |
| [getClient(ITokenProvider tokenProvider)](#getClient-com.aspose.email.ITokenProvider-) | 初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类 |
| [getClient(ITokenProvider tokenProvider, String tenantId)](#getClient-com.aspose.email.ITokenProvider-java.lang.String-) | 初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类 |
| [getEndpoint()](#getEndpoint--) | 获取或设置 Microsoft Graph REST API 端点。 |
| [getMultipleServicesTokenProvider()](#getMultipleServicesTokenProvider--) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [getProxy()](#getProxy--) | 获取或设置用于代理访问 Exchange 服务器的数据。 |
| [getResource()](#getResource--) | 获取或设置资源类型。 |
| [getResourceId()](#getResourceId--) | 获取或设置资源标识。 |
| [getTenantId()](#getTenantId--) | 获取或设置租户标识符 |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [getTokenProvider()](#getTokenProvider--) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEndpoint(String value)](#setEndpoint-java.lang.String-) | 获取或设置 Microsoft Graph REST API 端点。 |
| [setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)](#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [setProxy(System.Net.IWebProxy value)](#setProxy-com.aspose.ms.System.Net.IWebProxy-) | 获取或设置用于代理访问 Exchange 服务器的数据。 |
| [setResource(int value)](#setResource-int-) | 获取或设置资源类型。 |
| [setResourceId(String value)](#setResourceId-java.lang.String-) | 获取或设置资源标识。 |
| [setTenantId(String value)](#setTenantId-java.lang.String-) | 获取或设置租户标识符 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### close() {#close--}
```
public void close()
```




### dispose() {#dispose--}
```
public void dispose()
```


执行应用程序定义的任务，以释放、释放或重置非托管资源。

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClient(IMultipleServicesTokenProvider tokenProvider) {#getClient-com.aspose.email.IMultipleServicesTokenProvider-}
```
public static IGraphClient getClient(IMultipleServicesTokenProvider tokenProvider)
```


初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tokenProvider | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) | 令牌提供程序允许检索 OAuth 访问令牌 |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getClient(IMultipleServicesTokenProvider tokenProvider, String tenantId) {#getClient-com.aspose.email.IMultipleServicesTokenProvider-java.lang.String-}
```
public static IGraphClient getClient(IMultipleServicesTokenProvider tokenProvider, String tenantId)
```


初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tokenProvider | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) | 令牌提供程序允许检索 OAuth 访问令牌 |
| tenantId | java.lang.String | 租户是组织的表示。当组织或应用开发者与 Microsoft 建立关系（例如注册 Azure、Microsoft Intune 或 Microsoft 365）时，租户即为 Azure AD 的专用实例。 |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getClient(ITokenProvider tokenProvider) {#getClient-com.aspose.email.ITokenProvider-}
```
public static IGraphClient getClient(ITokenProvider tokenProvider)
```


初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | 令牌提供程序允许检索 OAuth 访问令牌 |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getClient(ITokenProvider tokenProvider, String tenantId) {#getClient-com.aspose.email.ITokenProvider-java.lang.String-}
```
public static IGraphClient getClient(ITokenProvider tokenProvider, String tenantId)
```


初始化基于 [GraphClient](../../com.aspose.email/graphclient) 的新实例类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | 令牌提供程序允许检索 OAuth 访问令牌 |
| tenantId | java.lang.String | 租户是组织的表示。当组织或应用开发者与 Microsoft 建立关系（例如注册 Azure、Microsoft Intune 或 Microsoft 365）时，租户即为 Azure AD 的专用实例。 |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getEndpoint() {#getEndpoint--}
```
public String getEndpoint()
```


获取或设置 Microsoft Graph REST API 端点。如果未指定，默认值为 "https://graph.microsoft.com"。

**Returns:**
java.lang.String
### getMultipleServicesTokenProvider() {#getMultipleServicesTokenProvider--}
```
public IMultipleServicesTokenProvider getMultipleServicesTokenProvider()
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Returns:**
[IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider)
### getProxy() {#getProxy--}
```
public System.Net.IWebProxy getProxy()
```


获取或设置用于代理访问 Exchange 服务器的数据。

**Returns:**
com.aspose.ms.System.Net.IWebProxy
### getResource() {#getResource--}
```
public int getResource()
```


获取或设置资源类型。

**Returns:**
int
### getResourceId() {#getResourceId--}
```
public String getResourceId()
```


获取或设置资源标识。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。

**Returns:**
java.lang.String
### getTenantId() {#getTenantId--}
```
public String getTenantId()
```


获取或设置租户标识符

**Returns:**
java.lang.String
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public ITokenProvider getTokenProvider()
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setEndpoint(String value) {#setEndpoint-java.lang.String-}
```
public void setEndpoint(String value)
```


获取或设置 Microsoft Graph REST API 端点。如果未指定，默认值为 "https://graph.microsoft.com"。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value) {#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-}
```
public void setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) |  |

### setProxy(System.Net.IWebProxy value) {#setProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public void setProxy(System.Net.IWebProxy value)
```


获取或设置用于代理访问 Exchange 服务器的数据。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

### setResource(int value) {#setResource-int-}
```
public void setResource(int value)
```


获取或设置资源类型。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setResourceId(String value) {#setResourceId-java.lang.String-}
```
public void setResourceId(String value)
```


获取或设置资源标识。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setTenantId(String value) {#setTenantId-java.lang.String-}
```
public void setTenantId(String value)
```


获取或设置租户标识符

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public void setTokenProvider(ITokenProvider value)
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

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

