---
title: "FreebusyResponse"
second_title: "Aspose.Email for Java API Reference"
description: "Ответ о занятости/свободном времени"
type: docs
weight: 271
url: /ru/java/com.aspose.email/freebusyresponse/
---

**Inheritance:**
java.lang.Object
```
public class FreebusyResponse
```

Ответ о занятости/свободном времени
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FreebusyResponse()](#FreebusyResponse--) | Инициализирует новый экземпляр класса FreebusyResponse. |
| [FreebusyResponse(Date timeMin, Date timeMax)](#FreebusyResponse-java.util.Date-java.util.Date-) | Инициализирует новый экземпляр класса FreebusyResponse. |
| [FreebusyResponse(Date timeMin, Date timeMax, System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> groups, System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> calendars)](#FreebusyResponse-java.util.Date-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyGroupInfo--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyCalendarInfo--) | Инициализирует новый экземпляр класса FreebusyResponse. |
## Поля

| Поле | Описание |
| --- | --- |
| [KIND](#KIND) | Тип ресурса 'calendar\\#freeBusy'. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendars()](#getCalendars--) | Список информации о занятости/свободном времени для календарей. |
| [getClass()](#getClass--) |  |
| [getGroups()](#getGroups--) | Расширение групп. |
| [getTimeMax()](#getTimeMax--) | Конец интервала для запроса. |
| [getTimeMin()](#getTimeMin--) | Начало интервала для запроса. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setTimeMax(Date value)](#setTimeMax-java.util.Date-) | Конец интервала для запроса. |
| [setTimeMin(Date value)](#setTimeMin-java.util.Date-) | Начало интервала для запроса. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FreebusyResponse() {#FreebusyResponse--}
```
public FreebusyResponse()
```


Инициализирует новый экземпляр класса FreebusyResponse.

### FreebusyResponse(Date timeMin, Date timeMax) {#FreebusyResponse-java.util.Date-java.util.Date-}
```
public FreebusyResponse(Date timeMin, Date timeMax)
```


Инициализирует новый экземпляр класса FreebusyResponse.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Начало интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |

### FreebusyResponse(Date timeMin, Date timeMax, System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> groups, System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> calendars) {#FreebusyResponse-java.util.Date-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyGroupInfo--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyCalendarInfo--}
```
public FreebusyResponse(Date timeMin, Date timeMax, System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> groups, System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> calendars)
```


Инициализирует новый экземпляр класса FreebusyResponse.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Начало интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |
| groups | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyGroupInfo> | Расширение групп. |
| calendars | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyCalendarInfo> | Список информации о занятости/свободном времени для календарей. |

### KIND {#KIND}
```
public static final String KIND
```


Тип ресурса 'calendar\\#freeBusy'.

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
### getCalendars() {#getCalendars--}
```
public final System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> getCalendars()
```


Список информации о занятости/свободном времени для календарей.

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyCalendarInfo>
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGroups() {#getGroups--}
```
public final System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> getGroups()
```


Расширение групп.

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyGroupInfo>
### getTimeMax() {#getTimeMax--}
```
public final Date getTimeMax()
```


Конец интервала для запроса.

**Returns:**
java.util.Date
### getTimeMin() {#getTimeMin--}
```
public final Date getTimeMin()
```


Начало интервала для запроса.

**Returns:**
java.util.Date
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




### setTimeMax(Date value) {#setTimeMax-java.util.Date-}
```
public final void setTimeMax(Date value)
```


Конец интервала для запроса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setTimeMin(Date value) {#setTimeMin-java.util.Date-}
```
public final void setTimeMin(Date value)
```


Начало интервала для запроса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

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

