---
title: "SecureEmailManager"
second_title: "Aspose.Email for Java API 参考"
description: "提供处理安全电子邮件方法的类。"
type: docs
weight: 657
url: /zh/java/com.aspose.email/secureemailmanager/
---

**Inheritance:**
java.lang.Object
```
public class SecureEmailManager
```

提供处理安全电子邮件方法的类。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SecureEmailManager()](#SecureEmailManager--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [attachSignature(MailMessage msg, SmimeKey key)](#attachSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-) | 创建指定 MailMessage 的副本并向其添加数字签名。 |
| [attachSignature(MailMessage msg, SmimeKey key, SignatureOptions options)](#attachSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-) | 创建指定 MailMessage 的副本并向其添加数字签名。 |
| [attachSignature(MapiMessage msg, SmimeKey key)](#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-) | 创建指定 MapiMessage 的副本并向其添加数字签名。 |
| [attachSignature(MapiMessage msg, SmimeKey key, SignatureOptions options)](#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-) | 创建指定 MapiMessage 的副本并向其添加数字签名。 |
| [checkSignature(MailMessage msg)](#checkSignature-com.aspose.email.MailMessage-) | 检查 MailMessage 签名。 |
| [checkSignature(MailMessage msg, SmimeKey key)](#checkSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-) | 检查 MailMessage 签名。 |
| [checkSignature(MapiMessage msg)](#checkSignature-com.aspose.email.MapiMessage-) | 检查 MapiMessage 签名。 |
| [checkSignature(MapiMessage msg, SmimeKey key)](#checkSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-) | 检查 MapiMessage 签名。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SecureEmailManager() {#SecureEmailManager--}
```
public SecureEmailManager()
```


### attachSignature(MailMessage msg, SmimeKey key) {#attachSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-}
```
public MailMessage attachSignature(MailMessage msg, SmimeKey key)
```


创建指定 MailMessage 的副本并向其添加数字签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | 源 MailMessage。 |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 证书。 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Signed MailMessage
### attachSignature(MailMessage msg, SmimeKey key, SignatureOptions options) {#attachSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-}
```
public MailMessage attachSignature(MailMessage msg, SmimeKey key, SignatureOptions options)
```


创建指定 MailMessage 的副本并向其添加数字签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | 源 MailMessage。 |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 证书。 |
| options | [SignatureOptions](../../com.aspose.email/signatureoptions) | 其他选项 [SignatureOptions](../../com.aspose.email/signatureoptions) |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Signed MailMessage
### attachSignature(MapiMessage msg, SmimeKey key) {#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-}
```
public MapiMessage attachSignature(MapiMessage msg, SmimeKey key)
```


创建指定 MapiMessage 的副本并向其添加数字签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | 源 MapiMessage。 |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 证书。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Signed MapiMessage
### attachSignature(MapiMessage msg, SmimeKey key, SignatureOptions options) {#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-}
```
public MapiMessage attachSignature(MapiMessage msg, SmimeKey key, SignatureOptions options)
```


创建指定 MapiMessage 的副本并向其添加数字签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | 源 MapiMessage。 |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 证书。 |
| options | [SignatureOptions](../../com.aspose.email/signatureoptions) | 其他选项 [SignatureOptions](../../com.aspose.email/signatureoptions) |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Signed MapiMessage
### checkSignature(MailMessage msg) {#checkSignature-com.aspose.email.MailMessage-}
```
public final SmimeResult checkSignature(MailMessage msg)
```


检查 MailMessage 签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | 要检查的 MailMessage。 |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
### checkSignature(MailMessage msg, SmimeKey key) {#checkSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-}
```
public final SmimeResult checkSignature(MailMessage msg, SmimeKey key)
```


检查 MailMessage 签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | 要检查的 MailMessage。 |
| key | [SmimeKey](../../com.aspose.email/smimekey) |  |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
### checkSignature(MapiMessage msg) {#checkSignature-com.aspose.email.MapiMessage-}
```
public final SmimeResult checkSignature(MapiMessage msg)
```


检查 MapiMessage 签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | 要检查的 MapiMessage。 |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
### checkSignature(MapiMessage msg, SmimeKey key) {#checkSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-}
```
public final SmimeResult checkSignature(MapiMessage msg, SmimeKey key)
```


检查 MapiMessage 签名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | 要检查的 MapiMessage。 |
| key | [SmimeKey](../../com.aspose.email/smimekey) |  |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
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

