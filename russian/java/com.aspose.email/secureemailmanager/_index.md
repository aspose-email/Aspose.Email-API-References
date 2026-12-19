---
title: "SecureEmailManager"
second_title: "Aspose.Email for Java API Reference"
description: "Класс, предоставляющий методы для работы с защищёнными электронными письмами."
type: docs
weight: 657
url: /ru/java/com.aspose.email/secureemailmanager/
---

**Inheritance:**
java.lang.Object
```
public class SecureEmailManager
```

Класс, предоставляющий методы для работы с защищёнными электронными письмами.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SecureEmailManager()](#SecureEmailManager--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [attachSignature(MailMessage msg, SmimeKey key)](#attachSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-) | Создаёт копию указанного MailMessage и добавляет к ней цифровую подпись. |
| [attachSignature(MailMessage msg, SmimeKey key, SignatureOptions options)](#attachSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-) | Создаёт копию указанного MailMessage и добавляет к ней цифровую подпись. |
| [attachSignature(MapiMessage msg, SmimeKey key)](#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-) | Создаёт копию указанного MapiMessage и добавляет к ней цифровую подпись. |
| [attachSignature(MapiMessage msg, SmimeKey key, SignatureOptions options)](#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-) | Создаёт копию указанного MapiMessage и добавляет к ней цифровую подпись. |
| [checkSignature(MailMessage msg)](#checkSignature-com.aspose.email.MailMessage-) | Проверка подписи MailMessage. |
| [checkSignature(MailMessage msg, SmimeKey key)](#checkSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-) | Проверка подписи MailMessage. |
| [checkSignature(MapiMessage msg)](#checkSignature-com.aspose.email.MapiMessage-) | Проверка подписи MapiMessage. |
| [checkSignature(MapiMessage msg, SmimeKey key)](#checkSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-) | Проверка подписи MapiMessage. |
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


Создаёт копию указанного MailMessage и добавляет к ней цифровую подпись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | Исходный MailMessage. |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 сертификат. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Signed MailMessage
### attachSignature(MailMessage msg, SmimeKey key, SignatureOptions options) {#attachSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-}
```
public MailMessage attachSignature(MailMessage msg, SmimeKey key, SignatureOptions options)
```


Создаёт копию указанного MailMessage и добавляет к ней цифровую подпись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | Исходный MailMessage. |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 сертификат. |
| options | [SignatureOptions](../../com.aspose.email/signatureoptions) | Дополнительные параметры [SignatureOptions](../../com.aspose.email/signatureoptions) |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Signed MailMessage
### attachSignature(MapiMessage msg, SmimeKey key) {#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-}
```
public MapiMessage attachSignature(MapiMessage msg, SmimeKey key)
```


Создаёт копию указанного MapiMessage и добавляет к ней цифровую подпись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | Исходный MapiMessage. |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 сертификат. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Signed MapiMessage
### attachSignature(MapiMessage msg, SmimeKey key, SignatureOptions options) {#attachSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-com.aspose.email.SignatureOptions-}
```
public MapiMessage attachSignature(MapiMessage msg, SmimeKey key, SignatureOptions options)
```


Создаёт копию указанного MapiMessage и добавляет к ней цифровую подпись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | Исходный MapiMessage. |
| key | [SmimeKey](../../com.aspose.email/smimekey) | X.509 сертификат. |
| options | [SignatureOptions](../../com.aspose.email/signatureoptions) | Дополнительные параметры [SignatureOptions](../../com.aspose.email/signatureoptions) |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Signed MapiMessage
### checkSignature(MailMessage msg) {#checkSignature-com.aspose.email.MailMessage-}
```
public final SmimeResult checkSignature(MailMessage msg)
```


Проверка подписи MailMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage для проверки. |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
### checkSignature(MailMessage msg, SmimeKey key) {#checkSignature-com.aspose.email.MailMessage-com.aspose.email.SmimeKey-}
```
public final SmimeResult checkSignature(MailMessage msg, SmimeKey key)
```


Проверка подписи MailMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage для проверки. |
| key | [SmimeKey](../../com.aspose.email/smimekey) |  |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
### checkSignature(MapiMessage msg) {#checkSignature-com.aspose.email.MapiMessage-}
```
public final SmimeResult checkSignature(MapiMessage msg)
```


Проверка подписи MapiMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | MapiMessage для проверки. |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
### checkSignature(MapiMessage msg, SmimeKey key) {#checkSignature-com.aspose.email.MapiMessage-com.aspose.email.SmimeKey-}
```
public final SmimeResult checkSignature(MapiMessage msg, SmimeKey key)
```


Проверка подписи MapiMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | [MapiMessage](../../com.aspose.email/mapimessage) | MapiMessage для проверки. |
| key | [SmimeKey](../../com.aspose.email/smimekey) |  |

**Returns:**
[SmimeResult](../../com.aspose.email/smimeresult) - Result of checking[SmimeResult](../../com.aspose.email/smimeresult)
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

