---
title: "GetUserSettingsResponse"
second_title: "Aspose.Email for Java API 参考"
description: "表示对单个用户的 GetUsersSettings 调用的响应。"
type: docs
weight: 277
url: /zh/java/com.aspose.email/getusersettingsresponse/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AutodiscoverResponse](../../com.aspose.email/autodiscoverresponse)
```
public final class GetUserSettingsResponse extends AutodiscoverResponse
```

表示对单个用户的 GetUsersSettings 调用的响应。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [GetUserSettingsResponse()](#GetUserSettingsResponse--) | 初始化 [GetUserSettingsResponse](../../com.aspose.email/getusersettingsresponse) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [<T>tryGetSettingValue(int setting)](#-T-tryGetSettingValue-int-) | 尝试获取用户设置值。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getErrorCode()](#getErrorCode--) | 获取服务返回的错误代码。 |
| [getErrorMessage()](#getErrorMessage--) | 获取服务返回的错误信息。 |
| [getRedirectTarget()](#getRedirectTarget--) | 获取 redirectionTarget（URL 或电子邮件地址） |
| [getSettings()](#getSettings--) | 获取用户请求的设置。 |
| [getSmtpAddress()](#getSmtpAddress--) | 获取此响应适用的 SMTP 地址。 |
| [getUserSettingErrors()](#getUserSettingErrors--) | 获取未能返回的设置的错误信息。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GetUserSettingsResponse() {#GetUserSettingsResponse--}
```
public GetUserSettingsResponse()
```


初始化 [GetUserSettingsResponse](../../com.aspose.email/getusersettingsresponse) 类的新实例。

### <T>tryGetSettingValue(int setting) {#-T-tryGetSettingValue-int-}
```
public T <T>tryGetSettingValue(int setting)
```


尝试获取用户设置值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 设置 | int | 该设置。 |

**Returns:**
T - 如果设置可用则为 True。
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
### getErrorCode() {#getErrorCode--}
```
public final int getErrorCode()
```


获取服务返回的错误代码。

**Returns:**
int
### getErrorMessage() {#getErrorMessage--}
```
public final String getErrorMessage()
```


获取服务返回的错误信息。

值：错误信息。

**Returns:**
java.lang.String
### getRedirectTarget() {#getRedirectTarget--}
```
public final String getRedirectTarget()
```


获取 redirectionTarget（URL 或电子邮件地址）

**Returns:**
java.lang.String
### getSettings() {#getSettings--}
```
public final System.Collections.Generic.IGenericDictionary<Integer,Object> getSettings()
```


获取用户请求的设置。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.Integer,java.lang.Object>
### getSmtpAddress() {#getSmtpAddress--}
```
public final String getSmtpAddress()
```


获取此响应适用的 SMTP 地址。

**Returns:**
java.lang.String
### getUserSettingErrors() {#getUserSettingErrors--}
```
public final System.Collections.ObjectModel.Collection<UserSettingError> getUserSettingErrors()
```


获取未能返回的设置的错误信息。

**Returns:**
com.aspose.ms.System.Collections.ObjectModel.Collection<com.aspose.email.UserSettingError>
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

