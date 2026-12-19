---
title: "SmimeResult"
second_title: "Aspose.Email for Java API 参考"
description: "此类包含检查安全电子邮件的结果。"
type: docs
weight: 673
url: /zh/java/com.aspose.email/smimeresult/
---

**Inheritance:**
java.lang.Object
```
public class SmimeResult
```

此类包含检查安全电子邮件的结果。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEncryptionCertificates()](#getEncryptionCertificates--) | 获取用于加密电子邮件的证书集合。 |
| [getError()](#getError--) | 获取检查时抛出的错误。 |
| [getSigningCertificates()](#getSigningCertificates--) | 获取用于签署电子邮件的证书集合。 |
| [hashCode()](#hashCode--) |  |
| [isSuccess()](#isSuccess--) | 如果检查成功则返回 true，否则返回 false。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getEncryptionCertificates() {#getEncryptionCertificates--}
```
public final List<X509Certificate> getEncryptionCertificates()
```


获取用于加密电子邮件的证书集合。

**Returns:**
java.util.List<java.security.cert.X509Certificate>
### getError() {#getError--}
```
public final RuntimeException getError()
```


获取检查时抛出的错误。

**Returns:**
java.lang.RuntimeException
### getSigningCertificates() {#getSigningCertificates--}
```
public final List<X509Certificate> getSigningCertificates()
```


获取用于签署电子邮件的证书集合。

**Returns:**
java.util.List<java.security.cert.X509Certificate>
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isSuccess() {#isSuccess--}
```
public final boolean isSuccess()
```


如果检查成功则返回 true，否则返回 false。

**Returns:**
boolean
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

