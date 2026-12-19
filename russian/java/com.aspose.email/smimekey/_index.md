---
title: "SmimeKey"
second_title: "Aspose.Email for Java API Reference"
description: "Обёртка вокруг PrivateKey и цепочки X509Certificate, используемых для подписи или расшифровки MIME‑сообщения."
type: docs
weight: 672
url: /ru/java/com.aspose.email/smimekey/
---

**Inheritance:**
java.lang.Object
```
public class SmimeKey
```

Обёртка вокруг PrivateKey и цепочки X509Certificate, используемых для подписи или расшифровки MIME‑сообщения.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SmimeKey(PrivateKey privateKey, X509Certificate[] certificateChain)](#SmimeKey-java.security.PrivateKey-java.security.cert.X509Certificate...-) | Создайте новый  SmimeKey  с указанным закрытым ключом и цепочкой сертификатов. |
| [SmimeKey(X509Certificate[] certificateChain)](#SmimeKey-java.security.cert.X509Certificate...-) | Создайте новый  SmimeKey  с указанным закрытым ключом и цепочкой сертификатов. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssociatedAddresses()](#getAssociatedAddresses--) | Собирает и возвращает список адресов электронной почты, связанных с \#getCertificate().getCertificate() этого  SmimeKey , путем анализа отличительного имени субъектов. |
| [getCertificate()](#getCertificate--) | Возвращает сертификат, содержащий открытый ключ, соответствующий закрытому ключу этого  SmimeKey . |
| [getCertificateChain()](#getCertificateChain--) | Возвращает цепочку сертификатов этого  SmimeKey , начиная с сертификата, содержащего открытый ключ, соответствующий закрытому ключу этого  SmimeKey , и заканчивая доверенным якорем. |
| [getClass()](#getClass--) |  |
| [getPrivateKey()](#getPrivateKey--) | Возвращает закрытый ключ этого  SmimeKey . |
| [hashCode()](#hashCode--) |  |
| [loadCertificate(InputStream stream)](#loadCertificate-java.io.InputStream-) | Загрузите новый  SmimeKey  с указанным сертификатом из строки -----CERTIFICATE----- |
| [loadCertificate(String crtPath)](#loadCertificate-java.lang.String-) | Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из строки -----CERTIFICATE----- |
| [loadPFX(InputStream stream, char[] password)](#loadPFX-java.io.InputStream-char---) | Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX |
| [loadPFX(InputStream stream, String alias, char[] password)](#loadPFX-java.io.InputStream-java.lang.String-char---) | Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX |
| [loadPFX(String pfxPath, char[] password)](#loadPFX-java.lang.String-char---) | Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX |
| [loadPFX(String pfxPath, String alias, char[] password)](#loadPFX-java.lang.String-java.lang.String-char---) | Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX |
| [loadPrivateKey(InputStream stream)](#loadPrivateKey-java.io.InputStream-) | Загрузить новый SmimeKey с указанным закрытым ключом из строки ---RSA PRIVATE KEY---. |
| [loadPrivateKey(String keyPath)](#loadPrivateKey-java.lang.String-) | Загрузить новый SmimeKey с указанным закрытым ключом из строки -----RSA PRIVATE KEY----- |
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


Создайте новый  SmimeKey  с указанным закрытым ключом и цепочкой сертификатов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| privateKey | java.security.PrivateKey | PrivateKey этого SmimeKey |
| certificateChain | java.security.cert.X509Certificate[] | Цепочка X509Certificate этого SmimeKey, начинающаяся с сертификата, содержащего открытый ключ, соответствующий указанному закрытому ключу, и заканчивающаяся доверенным корневым сертификатом. |

### SmimeKey(X509Certificate[] certificateChain) {#SmimeKey-java.security.cert.X509Certificate...-}
```
public SmimeKey(X509Certificate[] certificateChain)
```


Создайте новый  SmimeKey  с указанным закрытым ключом и цепочкой сертификатов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| certificateChain | java.security.cert.X509Certificate[] | Цепочка X509Certificate этого SmimeKey, начинающаяся с сертификата, содержащего открытый ключ, соответствующий указанному закрытому ключу, и заканчивающаяся доверенным корневым сертификатом. |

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
### getAssociatedAddresses() {#getAssociatedAddresses--}
```
public List<String> getAssociatedAddresses()
```


Собирает и возвращает список адресов электронной почты, связанных с \#getCertificate().getCertificate() этого  SmimeKey , путем анализа отличительного имени субъектов.

**Returns:**
java.util.List<java.lang.String> - Collections\#unmodifiableList(List).unmodifiableList(List) адресов электронной почты.
### getCertificate() {#getCertificate--}
```
public X509Certificate getCertificate()
```


Возвращает сертификат, содержащий открытый ключ, соответствующий закрытому ключу этого  SmimeKey .

**Returns:**
java.security.cert.X509Certificate - X509Certificate.
### getCertificateChain() {#getCertificateChain--}
```
public X509Certificate[] getCertificateChain()
```


Возвращает цепочку сертификатов этого  SmimeKey , начиная с сертификата, содержащего открытый ключ, соответствующий закрытому ключу этого  SmimeKey , и заканчивая доверенным якорем.

**Returns:**
java.security.cert.X509Certificate[] - Цепочка X509Certificate.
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


Возвращает закрытый ключ этого  SmimeKey .

**Returns:**
java.security.PrivateKey - PrivateKey.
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


Загрузите новый  SmimeKey  с указанным сертификатом из строки -----CERTIFICATE-----

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | InputStream для чтения сертификата. |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadCertificate(String crtPath) {#loadCertificate-java.lang.String-}
```
public static SmimeKey loadCertificate(String crtPath)
```


Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из строки -----CERTIFICATE-----

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| crtPath | java.lang.String | Путь к файлу, содержащему сертификат. |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(InputStream stream, char[] password) {#loadPFX-java.io.InputStream-char---}
```
public static SmimeKey loadPFX(InputStream stream, char[] password)
```


Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | InputStream для чтения хранилища PFX. |
| пароль | char[] | Пароль для разблокировки хранилища PFX. |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(InputStream stream, String alias, char[] password) {#loadPFX-java.io.InputStream-java.lang.String-char---}
```
public static SmimeKey loadPFX(InputStream stream, String alias, char[] password)
```


Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | InputStream для чтения хранилища PFX. |
| alias | java.lang.String | Псевдоним (alias) записи ключа в хранилище PFX. |
| пароль | char[] | Пароль для разблокировки хранилища PFX. |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(String pfxPath, char[] password) {#loadPFX-java.lang.String-char---}
```
public static SmimeKey loadPFX(String pfxPath, char[] password)
```


Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pfxPath | java.lang.String | Путь к файлу PFX |
| пароль | char[] | Пароль для разблокировки хранилища PFX. |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPFX(String pfxPath, String alias, char[] password) {#loadPFX-java.lang.String-java.lang.String-char---}
```
public static SmimeKey loadPFX(String pfxPath, String alias, char[] password)
```


Загрузить новый SmimeKey с указанным закрытым ключом и сертификатом из хранилища PFX

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pfxPath | java.lang.String | Путь к файлу PFX |
| alias | java.lang.String | Псевдоним (alias) записи ключа в хранилище PFX. |
| пароль | char[] | Пароль для разблокировки хранилища PFX. |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPrivateKey(InputStream stream) {#loadPrivateKey-java.io.InputStream-}
```
public static SmimeKey loadPrivateKey(InputStream stream)
```


Загрузить новый SmimeKey с указанным закрытым ключом из строки ---RSA PRIVATE KEY---.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | InputStream для чтения закрытого ключа. |

**Returns:**
[SmimeKey](../../com.aspose.email/smimekey)
### loadPrivateKey(String keyPath) {#loadPrivateKey-java.lang.String-}
```
public static SmimeKey loadPrivateKey(String keyPath)
```


Загрузить новый SmimeKey с указанным закрытым ключом из строки -----RSA PRIVATE KEY-----

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| keyPath | java.lang.String | Путь к файлу, содержащему закрытый ключ. |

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

