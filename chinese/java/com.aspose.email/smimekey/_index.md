---
title: "SmimeKey"
second_title: "Aspose.Email for Java API 参考"
description: "一个包装 PrivateKey 和 X509Certificate 链的封装，用于签署或解密 MIME 消息。"
type: docs
weight: 672
url: /zh/java/com.aspose.email/smimekey/
---

**Inheritance:**
java.lang.Object
```
public class SmimeKey
```

一个包装 PrivateKey 和 X509Certificate 链的封装，用于签署或解密 MIME 消息。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SmimeKey(PrivateKey privateKey, X509Certificate[] certificateChain)](#SmimeKey-java.security.PrivateKey-java.security.cert.X509Certificate...-) | 使用给定的私钥和证书链创建一个新的 SmimeKey。 |
| [SmimeKey(X509Certificate[] certificateChain)](#SmimeKey-java.security.cert.X509Certificate...-) | 使用给定的私钥和证书链创建一个新的 SmimeKey。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssociatedAddresses()](#getAssociatedAddresses--) | 通过检查主题的可分辨名称，编译并返回与此 SmimeKey 的 \#getCertificate().getCertificate() 关联的电子邮件地址列表。 |
| [getCertificate()](#getCertificate--) | 返回持有与此 SmimeKey 的私钥对应的公钥的证书。 |
| [getCertificateChain()](#getCertificateChain--) | 返回此 SmimeKey 的证书链，以持有与该 SmimeKey 私钥对应的公钥的证书开始，以受信任锚结束。 |
| [getClass()](#getClass--) |  |
| [getPrivateKey()](#getPrivateKey--) | 返回此 SmimeKey 的私钥。 |
| [hashCode()](#hashCode--) |  |
| [loadCertificate(InputStream stream)](#loadCertificate-java.io.InputStream-) | 使用给定的证书从字符串 -----CERTIFICATE----- 加载一个新的 SmimeKey。 |
| [loadCertificate(String crtPath)](#loadCertificate-java.lang.String-) | 使用给定的私钥和证书从字符串 -----CERTIFICATE----- 加载一个新的 SmimeKey。 |
| [loadPFX(InputStream stream, char[] password)](#loadPFX-java.io.InputStream-char---) | 从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。 |
| [loadPFX(InputStream stream, String alias, char[] password)](#loadPFX-java.io.InputStream-java.lang.String-char---) | 从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。 |
| [loadPFX(String pfxPath, char[] password)](#loadPFX-java.lang.String-char---) | 从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。 |
| [loadPFX(String pfxPath, String alias, char[] password)](#loadPFX-java.lang.String-java.lang.String-char---) | 从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。 |
| [loadPrivateKey(InputStream stream)](#loadPrivateKey-java.io.InputStream-) | 使用给定的私钥从字符串 ---RSA PRIVATE KEY--- 加载一个新的 SmimeKey。 |
| [loadPrivateKey(String keyPath)](#loadPrivateKey-java.lang.String-) | 从字符串 -----RSA PRIVATE KEY----- 加载一个新的 SmimeKey，使用给定的私钥 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SmimeKey(PrivateKey privateKey, X509Certificate[] certificateChain) {#SmimeKey-java.security.PrivateKey-java.security.cert.X509Certificate...-}
```
public SmimeKey(PrivateKey privateKey, X509Certificate[] certificateChain)
```


使用给定的私钥和证书链创建一个新的 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| privateKey | java.security.PrivateKey | 此 SmimeKey 的 PrivateKey |
| certificateChain | java.security.cert.X509Certificate[] | 此 SmimeKey 的 X509Certificate 链，起始于包含与给定私钥对应的公钥的证书，结束于受信任锚点。 |

### SmimeKey(X509Certificate[] certificateChain) {#SmimeKey-java.security.cert.X509Certificate...-}
```
public SmimeKey(X509Certificate[] certificateChain)
```


使用给定的私钥和证书链创建一个新的 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| certificateChain | java.security.cert.X509Certificate[] | 此 SmimeKey 的 X509Certificate 链，起始于包含与给定私钥对应的公钥的证书，结束于受信任锚点。 |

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
### getAssociatedAddresses() {#getAssociatedAddresses--}
```
public List<String> getAssociatedAddresses()
```


通过检查主题的可分辨名称，编译并返回与此 SmimeKey 的 \#getCertificate().getCertificate() 关联的电子邮件地址列表。

**Returns:**
java.util.List<java.lang.String> - 一个 Collections\#unmodifiableList(List).unmodifiableList(List) 的电子邮件地址列表。
### getCertificate() {#getCertificate--}
```
public X509Certificate getCertificate()
```


返回持有与此 SmimeKey 的私钥对应的公钥的证书。

**Returns:**
java.security.cert.X509Certificate - 该 X509Certificate。
### getCertificateChain() {#getCertificateChain--}
```
public X509Certificate[] getCertificateChain()
```


返回此 SmimeKey 的证书链，以持有与该 SmimeKey 私钥对应的公钥的证书开始，以受信任锚结束。

**Returns:**
java.security.cert.X509Certificate[] - 该 X509Certificate 链。
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getPrivateKey() {#getPrivateKey--}
```
public PrivateKey getPrivateKey()
```


返回此 SmimeKey 的私钥。

**Returns:**
java.security.PrivateKey - 该 PrivateKey。
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### loadCertificate(InputStream stream) {#loadCertificate-java.io.InputStream-}
```
public static SmimeKey loadCertificate(InputStream stream)
```


使用给定的证书从字符串 -----CERTIFICATE----- 加载一个新的 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 用于读取证书的 InputStream。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadCertificate(String crtPath) {#loadCertificate-java.lang.String-}
```
public static SmimeKey loadCertificate(String crtPath)
```


使用给定的私钥和证书从字符串 -----CERTIFICATE----- 加载一个新的 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| crtPath | java.lang.String | 包含证书的文件路径。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(InputStream stream, char[] password) {#loadPFX-java.io.InputStream-char---}
```
public static SmimeKey loadPFX(InputStream stream, char[] password)
```


从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 用于读取 PFX 存储的 InputStream。 |
| 密码 | char[] | 用于解锁 PFX 存储的密码。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(InputStream stream, String alias, char[] password) {#loadPFX-java.io.InputStream-java.lang.String-char---}
```
public static SmimeKey loadPFX(InputStream stream, String alias, char[] password)
```


从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 用于读取 PFX 存储的 InputStream。 |
| alias | java.lang.String | PFX 存储中密钥条目的别名。 |
| 密码 | char[] | 用于解锁 PFX 存储的密码。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(String pfxPath, char[] password) {#loadPFX-java.lang.String-char---}
```
public static SmimeKey loadPFX(String pfxPath, char[] password)
```


从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pfxPath | java.lang.String | PFX 文件的路径 |
| 密码 | char[] | 用于解锁 PFX 存储的密码。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(String pfxPath, String alias, char[] password) {#loadPFX-java.lang.String-java.lang.String-char---}
```
public static SmimeKey loadPFX(String pfxPath, String alias, char[] password)
```


从 PFX 存储加载具有给定私钥和证书的新 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pfxPath | java.lang.String | PFX 文件的路径 |
| alias | java.lang.String | PFX 存储中密钥条目的别名。 |
| 密码 | char[] | 用于解锁 PFX 存储的密码。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPrivateKey(InputStream stream) {#loadPrivateKey-java.io.InputStream-}
```
public static SmimeKey loadPrivateKey(InputStream stream)
```


使用给定的私钥从字符串 ---RSA PRIVATE KEY--- 加载一个新的 SmimeKey。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 用于读取私钥的 InputStream。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPrivateKey(String keyPath) {#loadPrivateKey-java.lang.String-}
```
public static SmimeKey loadPrivateKey(String keyPath)
```


从字符串 -----RSA PRIVATE KEY----- 加载一个新的 SmimeKey，使用给定的私钥

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| keyPath | java.lang.String | 包含私钥的文件路径。 |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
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

