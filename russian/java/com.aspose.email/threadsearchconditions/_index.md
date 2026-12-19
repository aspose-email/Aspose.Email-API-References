---
title: "ThreadSearchConditions"
second_title: "Aspose.Email for Java API Reference"
description: "Предоставляет условия поиска для получения цепочки писем."
type: docs
weight: 709
url: /ru/java/com.aspose.email/threadsearchconditions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseSearchConditions](../../com.aspose.email/basesearchconditions)
```
public final class ThreadSearchConditions extends BaseSearchConditions
```

Предоставляет условия поиска для получения цепочки электронных писем. Совместимо с расширением THREAD IMAP, описанным по адресу https://tools.ietf.org/html/rfc5256
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ThreadSearchConditions()](#ThreadSearchConditions--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAlgorithm()](#getAlgorithm--) | Получает или задает алгоритм потоковой обработки, поддерживаемый сервером IMAP. |
| [getCharset()](#getCharset--) | Получает или задает набор символов. |
| [getClass()](#getClass--) |  |
| [getSince()](#getSince--) | Получает или задает дату сообщения, с которой критерии поиска соответствуют. |
| [getText()](#getText--) | Получает или задает текст темы. |
| [getUseUId()](#getUseUId--) | Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAlgorithm(String value)](#setAlgorithm-java.lang.String-) | Получает или задает алгоритм потоковой обработки, поддерживаемый сервером IMAP. |
| [setCharset(String value)](#setCharset-java.lang.String-) | Получает или задает набор символов. |
| [setSince(Date value)](#setSince-java.util.Date-) | Получает или задает дату сообщения, с которой критерии поиска соответствуют. |
| [setText(String value)](#setText-java.lang.String-) | Получает или задает текст темы. |
| [setUseUId(boolean value)](#setUseUId-boolean-) | Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ThreadSearchConditions() {#ThreadSearchConditions--}
```
public ThreadSearchConditions()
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
### getAlgorithm() {#getAlgorithm--}
```
public final String getAlgorithm()
```


Получает или задает алгоритм потоковой обработки, поддерживаемый сервером IMAP.

**Returns:**
java.lang.String
### getCharset() {#getCharset--}
```
public final String getCharset()
```


Получает или задает набор символов. Указывает набор символов строк, которые появляются в критериях поиска.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getSince() {#getSince--}
```
public final Date getSince()
```


Получает или задает дату сообщения, с которой критерии поиска соответствуют.

**Returns:**
java.util.Date
### getText() {#getText--}
```
public final String getText()
```


Получает или задает текст темы.

**Returns:**
java.lang.String
### getUseUId() {#getUseUId--}
```
public final boolean getUseUId()
```


Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений.

**Returns:**
boolean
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




### setAlgorithm(String value) {#setAlgorithm-java.lang.String-}
```
public final void setAlgorithm(String value)
```


Получает или задает алгоритм потоковой обработки, поддерживаемый сервером IMAP.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setCharset(String value) {#setCharset-java.lang.String-}
```
public final void setCharset(String value)
```


Получает или задает набор символов. Указывает набор символов строк, которые появляются в критериях поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setSince(Date value) {#setSince-java.util.Date-}
```
public final void setSince(Date value)
```


Получает или задает дату сообщения, с которой критерии поиска соответствуют.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setText(String value) {#setText-java.lang.String-}
```
public final void setText(String value)
```


Получает или задает текст темы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseUId(boolean value) {#setUseUId-boolean-}
```
public final void setUseUId(boolean value)
```


Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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

