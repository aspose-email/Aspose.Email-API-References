---
title: "MessageValidator"
second_title: "Aspose.Email for Java API Reference"
description: "Проверщик сообщений."
type: docs
weight: 538
url: /ru/java/com.aspose.email/messagevalidator/
---

**Inheritance:**
java.lang.Object
```
public class MessageValidator
```

Проверщик сообщений.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MessageValidator()](#MessageValidator--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [validate(InputStream stream)](#validate-java.io.InputStream-) | Проверить поток как сообщение. |
| [validate(String fileName)](#validate-java.lang.String-) | Проверить файл как сообщение. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MessageValidator() {#MessageValidator--}
```
public MessageValidator()
```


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
### validate(InputStream stream) {#validate-java.io.InputStream-}
```
public static MessageValidationResult validate(InputStream stream)
```


Проверить поток как сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Исходный поток java.io.InputStream. |

**Returns:**
[MessageValidationResult](../../com.aspose.email/messagevalidationresult) - Result of validation[MessageValidationResult](../../com.aspose.email/messagevalidationresult).
### validate(String fileName) {#validate-java.lang.String-}
```
public static MessageValidationResult validate(String fileName)
```


Проверить файл как сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Путь к исходному файлу pathString. |

**Returns:**
[MessageValidationResult](../../com.aspose.email/messagevalidationresult) - Result of validation[MessageValidationResult](../../com.aspose.email/messagevalidationresult).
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

