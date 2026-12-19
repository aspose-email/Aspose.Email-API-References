---
title: "SmimeResult"
second_title: "Aspose.Email for Java API Reference"
description: "Этот класс содержит результаты проверки защищённых электронных писем."
type: docs
weight: 673
url: /ru/java/com.aspose.email/smimeresult/
---

**Inheritance:**
java.lang.Object
```
public class SmimeResult
```

Этот класс содержит результаты проверки защищённых электронных писем.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEncryptionCertificates()](#getEncryptionCertificates--) | Получает коллекцию сертификатов, с помощью которых письмо было зашифровано. |
| [getError()](#getError--) | Получает ошибку, которая была выброшена во время проверки. |
| [getSigningCertificates()](#getSigningCertificates--) | Получает коллекцию сертификатов, с помощью которых письмо было подписано. |
| [hashCode()](#hashCode--) |  |
| [isSuccess()](#isSuccess--) | Возвращает true, если проверка прошла успешно, иначе false. |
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
### getEncryptionCertificates() {#getEncryptionCertificates--}
```
public final List<X509Certificate> getEncryptionCertificates()
```


Получает коллекцию сертификатов, с помощью которых письмо было зашифровано.

**Returns:**
java.util.List<java.security.cert.X509Certificate>
### getError() {#getError--}
```
public final RuntimeException getError()
```


Получает ошибку, которая была выброшена во время проверки.

**Returns:**
java.lang.RuntimeException
### getSigningCertificates() {#getSigningCertificates--}
```
public final List<X509Certificate> getSigningCertificates()
```


Получает коллекцию сертификатов, с помощью которых письмо было подписано.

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


Возвращает true, если проверка прошла успешно, иначе false.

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

