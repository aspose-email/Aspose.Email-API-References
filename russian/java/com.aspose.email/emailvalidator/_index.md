---
title: "EmailValidator"
second_title: "Aspose.Email for Java API Reference"
description: "Класс EmailValidator предоставляет возможность проверять адреса электронной почты."
type: docs
weight: 171
url: /ru/java/com.aspose.email/emailvalidator/
---

**Inheritance:**
java.lang.Object
```
public final class EmailValidator
```

Класс EmailValidator предоставляет возможность проверять адреса электронной почты.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [EmailValidator()](#EmailValidator--) | Создайте экземпляр EmailValidator. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDnsServers()](#getDnsServers--) | Получает или задает список Dns‑серверов, используемых при проверке электронной почты. |
| [getTimeout()](#getTimeout--) | Получает или задает длительность (в миллисекундах) до истечения времени ожидания запроса. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDnsServers(String[] value)](#setDnsServers-java.lang.String---) | Получает или задает список Dns‑серверов, используемых при проверке электронной почты. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает длительность (в миллисекундах) до истечения времени ожидания запроса. |
| [toString()](#toString--) |  |
| [validate(String mailAddress, ValidationResult[] result)](#validate-java.lang.String-com.aspose.email.ValidationResult---) | Проверьте адрес электронной почты с использованием политики проверки MailServer. |
| [validate(String mailAddress, int policy, ValidationResult[] result)](#validate-java.lang.String-int-com.aspose.email.ValidationResult---) | Проверка адреса электронной почты |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EmailValidator() {#EmailValidator--}
```
public EmailValidator()
```


Создайте экземпляр EmailValidator.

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
### getDnsServers() {#getDnsServers--}
```
public final String[] getDnsServers()
```


Получает или задает список Dns‑серверов, используемых при проверке электронной почты.

**Returns:**
java.lang.String[]
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


Получает или задает длительность (в миллисекундах) до истечения времени ожидания запроса.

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


Получает или задает список Dns‑серверов, используемых при проверке электронной почты.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String[] |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


Получает или задает длительность (в миллисекундах) до истечения времени ожидания запроса.

**Parameters:**
| Параметр | Тип | Описание |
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


Проверьте адрес электронной почты с использованием политики проверки MailServer.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailAddress | java.lang.String | Адрес Email, подлежащий проверке. |
| result | [ValidationResult\[\]](../../com.aspose.email/validationresult) | Результат проверки. |

### validate(String mailAddress, int policy, ValidationResult[] result) {#validate-java.lang.String-int-com.aspose.email.ValidationResult---}
```
public final void validate(String mailAddress, int policy, ValidationResult[] result)
```


Проверка адреса электронной почты

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mailAddress | java.lang.String | Почтовый адрес, подлежащий проверке. |
| policy | int | Политика процесса проверки. |
| result | [ValidationResult\[\]](../../com.aspose.email/validationresult) | Результат процесса проверки. |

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

