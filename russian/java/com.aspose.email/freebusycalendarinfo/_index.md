---
title: "FreebusyCalendarInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Определяет список информации о занятости/свободном времени для указанного календаря."
type: docs
weight: 268
url: /ru/java/com.aspose.email/freebusycalendarinfo/
---

**Inheritance:**
java.lang.Object
```
public class FreebusyCalendarInfo
```

Определяет список информации о занятости/свободном времени для указанного календаря.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FreebusyCalendarInfo()](#FreebusyCalendarInfo--) | Инициализирует новый экземпляр класса FreebusyCalendarInfo. |
| [FreebusyCalendarInfo(String calendarId, ErrorDetails[] errors)](#FreebusyCalendarInfo-java.lang.String-com.aspose.email.ErrorDetails---) | Инициализирует новый экземпляр класса FreebusyCalendarInfo. |
| [FreebusyCalendarInfo(String calendarId, Range[] busy)](#FreebusyCalendarInfo-java.lang.String-com.aspose.email.Range---) | Инициализирует новый экземпляр класса FreebusyCalendarInfo. |
| [FreebusyCalendarInfo(String calendarId, Iterable<ErrorDetails> errors, Iterable<Range> busy)](#FreebusyCalendarInfo-java.lang.String-java.lang.Iterable-com.aspose.email.ErrorDetails--java.lang.Iterable-com.aspose.email.Range--) | Инициализирует новый экземпляр класса FreebusyCalendarInfo. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBusy()](#getBusy--) | Список временных диапазонов, в течение которых этот календарь считается занятым. |
| [getCalendarId()](#getCalendarId--) | Идентификатор календаря |
| [getClass()](#getClass--) |  |
| [getErrors()](#getErrors--) | Необязательные ошибки (если вычисление для календаря не удалось). |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendarId(String value)](#setCalendarId-java.lang.String-) | Идентификатор календаря |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FreebusyCalendarInfo() {#FreebusyCalendarInfo--}
```
public FreebusyCalendarInfo()
```


Инициализирует новый экземпляр класса FreebusyCalendarInfo.

### FreebusyCalendarInfo(String calendarId, ErrorDetails[] errors) {#FreebusyCalendarInfo-java.lang.String-com.aspose.email.ErrorDetails---}
```
public FreebusyCalendarInfo(String calendarId, ErrorDetails[] errors)
```


Инициализирует новый экземпляр класса FreebusyCalendarInfo.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря |
| errors | [ErrorDetails\[\]](../../com.aspose.email/errordetails) | Необязательные ошибки (если вычисление для календаря не удалось). |

### FreebusyCalendarInfo(String calendarId, Range[] busy) {#FreebusyCalendarInfo-java.lang.String-com.aspose.email.Range---}
```
public FreebusyCalendarInfo(String calendarId, Range[] busy)
```


Инициализирует новый экземпляр класса FreebusyCalendarInfo.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря |
| busy | [Range\[\]](../../com.aspose.email/range) | Список временных диапазонов, в течение которых этот календарь считается занятым. |

### FreebusyCalendarInfo(String calendarId, Iterable<ErrorDetails> errors, Iterable<Range> busy) {#FreebusyCalendarInfo-java.lang.String-java.lang.Iterable-com.aspose.email.ErrorDetails--java.lang.Iterable-com.aspose.email.Range--}
```
public FreebusyCalendarInfo(String calendarId, Iterable<ErrorDetails> errors, Iterable<Range> busy)
```


Инициализирует новый экземпляр класса FreebusyCalendarInfo.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря |
| ошибки | java.lang.Iterable<com.aspose.email.ErrorDetails> | Необязательные ошибки (если вычисление для календаря не удалось). |
| занят | java.lang.Iterable<com.aspose.email.Range> | Список временных диапазонов, в течение которых этот календарь считается занятым. |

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
### getBusy() {#getBusy--}
```
public final List<Range> getBusy()
```


Список временных диапазонов, в течение которых этот календарь считается занятым.

**Returns:**
java.util.List<com.aspose.email.Range>
### getCalendarId() {#getCalendarId--}
```
public final String getCalendarId()
```


Идентификатор календаря

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getErrors() {#getErrors--}
```
public final List<ErrorDetails> getErrors()
```


Необязательные ошибки (если вычисление для календаря не удалось).

**Returns:**
java.util.List<com.aspose.email.ErrorDetails>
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




### setCalendarId(String value) {#setCalendarId-java.lang.String-}
```
public final void setCalendarId(String value)
```


Идентификатор календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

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

