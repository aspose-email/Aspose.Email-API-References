---
title: "EmailValidator"
second_title: "Aspose.Email for Java API 参考"
description: "EmailValidator 类提供验证电子邮件地址的功能。"
type: docs
weight: 171
url: /zh/java/com.aspose.email/emailvalidator/
---

**Inheritance:**
java.lang.Object
```
public final class EmailValidator
```

EmailValidator 类提供验证电子邮件地址的功能。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [EmailValidator()](#EmailValidator--) | 创建 EmailValidator 的实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDnsServers()](#getDnsServers--) | 获取或设置用于电子邮件验证的 Dns 服务器列表。 |
| [getTimeout()](#getTimeout--) | 获取或设置请求超时前的时间长度（以毫秒为单位）。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDnsServers(String[] value)](#setDnsServers-java.lang.String---) | 获取或设置用于电子邮件验证的 Dns 服务器列表。 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置请求超时前的时间长度（以毫秒为单位）。 |
| [toString()](#toString--) |  |
| [validate(String mailAddress, ValidationResult[] result)](#validate-java.lang.String-com.aspose.email.ValidationResult---) | 使用 MailServer 验证策略验证电子邮件地址。 |
| [validate(String mailAddress, int policy, ValidationResult[] result)](#validate-java.lang.String-int-com.aspose.email.ValidationResult---) | 正在验证电子邮件地址 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EmailValidator() {#EmailValidator--}
```
public EmailValidator()
```


创建 EmailValidator 的实例。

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
### getDnsServers() {#getDnsServers--}
```
public final String[] getDnsServers()
```


获取或设置用于电子邮件验证的 Dns 服务器列表。

**Returns:**
java.lang.String[]
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


获取或设置请求超时前的时间长度（以毫秒为单位）。

**Returns:**
int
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




### setDnsServers(String[] value) {#setDnsServers-java.lang.String---}
```
public final void setDnsServers(String[] value)
```


获取或设置用于电子邮件验证的 Dns 服务器列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String[] |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


获取或设置请求超时前的时间长度（以毫秒为单位）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### validate(String mailAddress, ValidationResult[] result) {#validate-java.lang.String-com.aspose.email.ValidationResult---}
```
public final void validate(String mailAddress, ValidationResult[] result)
```


使用 MailServer 验证策略验证电子邮件地址。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailAddress | java.lang.String | 待验证的电子邮件地址。 |
| result | [ValidationResult\[\]](../../com.aspose.email/validationresult) | 验证的结果。 |

### validate(String mailAddress, int policy, ValidationResult[] result) {#validate-java.lang.String-int-com.aspose.email.ValidationResult---}
```
public final void validate(String mailAddress, int policy, ValidationResult[] result)
```


正在验证电子邮件地址

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailAddress | java.lang.String | 待验证的邮件地址。 |
| policy | int | 验证过程的策略。 |
| result | [ValidationResult\[\]](../../com.aspose.email/validationresult) | 验证过程的结果。 |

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

