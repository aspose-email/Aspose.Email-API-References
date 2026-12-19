---
title: "FreebusyQuery"
second_title: "Aspose.Email for Java API Reference"
description: "Запрашивает информацию о занятости/свободном времени для набора календарей."
type: docs
weight: 270
url: /ru/java/com.aspose.email/freebusyquery/
---

**Inheritance:**
java.lang.Object
```
public class FreebusyQuery
```

Запрашивает информацию о занятости/свободном времени для набора календарей.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FreebusyQuery()](#FreebusyQuery--) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery(Date timeMin, Date timeMax, Iterable<String> items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.Iterable-java.lang.String--) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Iterable<String> items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Iterable-java.lang.String--) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, Iterable<String> items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.Iterable-java.lang.String--) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery(Date timeMin, Date timeMax, String[] items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String...-) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, String[] items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.String...-) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, String[] items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.String...-) | Инициализирует новый экземпляр класса FreebusyQuery. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendarExpansionMax()](#getCalendarExpansionMax--) | Максимальное количество календарей, для которых предоставляется информация FreeBusy. |
| [getClass()](#getClass--) |  |
| [getGroupExpansionMax()](#getGroupExpansionMax--) | Максимальное количество идентификаторов календарей, предоставляемых для одной группы. |
| [getItems()](#getItems--) | Список календарей и/или групп для запроса. |
| [getTimeMax()](#getTimeMax--) | Конец интервала для запроса. |
| [getTimeMin()](#getTimeMin--) | Начало интервала для запроса. |
| [getTimeZone()](#getTimeZone--) | Часовой пояс, используемый в ответе. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendarExpansionMax(Integer value)](#setCalendarExpansionMax-java.lang.Integer-) | Максимальное количество календарей, для которых предоставляется информация FreeBusy. |
| [setGroupExpansionMax(Integer value)](#setGroupExpansionMax-java.lang.Integer-) | Максимальное количество идентификаторов календарей, предоставляемых для одной группы. |
| [setTimeMax(Date value)](#setTimeMax-java.util.Date-) | Конец интервала для запроса. |
| [setTimeMin(Date value)](#setTimeMin-java.util.Date-) | Начало интервала для запроса. |
| [setTimeZone(String value)](#setTimeZone-java.lang.String-) | Часовой пояс, используемый в ответе. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FreebusyQuery() {#FreebusyQuery--}
```
public FreebusyQuery()
```


Инициализирует новый экземпляр класса FreebusyQuery.

### FreebusyQuery(Date timeMin, Date timeMax, Iterable<String> items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.Iterable-java.lang.String--}
```
public FreebusyQuery(Date timeMin, Date timeMax, Iterable<String> items)
```


Инициализирует новый экземпляр класса FreebusyQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Конец интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |
| items | java.lang.Iterable<java.lang.String> | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Iterable<String> items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Iterable-java.lang.String--}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Iterable<String> items)
```


Инициализирует новый экземпляр класса FreebusyQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Конец интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |
| timeZone | java.lang.String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| items | java.lang.Iterable<java.lang.String> | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, Iterable<String> items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.Iterable-java.lang.String--}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, Iterable<String> items)
```


Инициализирует новый экземпляр класса FreebusyQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Конец интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |
| timeZone | java.lang.String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| groupExpansionMax | java.lang.Integer | Максимальное количество идентификаторов календарей, предоставляемых для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой количество участников превышает это значение. |
| calendarExpansionMax | java.lang.Integer | Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно. |
| items | java.lang.Iterable<java.lang.String> | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### FreebusyQuery(Date timeMin, Date timeMax, String[] items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String...-}
```
public FreebusyQuery(Date timeMin, Date timeMax, String[] items)
```


Инициализирует новый экземпляр класса FreebusyQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Конец интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |
| items | java.lang.String[] | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, String[] items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.String...-}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, String[] items)
```


Инициализирует новый экземпляр класса FreebusyQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Конец интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |
| timeZone | java.lang.String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| items | java.lang.String[] | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, String[] items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.String...-}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, String[] items)
```


Инициализирует новый экземпляр класса FreebusyQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | java.util.Date | Конец интервала для запроса. |
| timeMax | java.util.Date | Конец интервала для запроса. |
| timeZone | java.lang.String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| groupExpansionMax | java.lang.Integer | Максимальное количество идентификаторов календарей, предоставляемых для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой количество участников превышает это значение. |
| calendarExpansionMax | java.lang.Integer | Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно. |
| items | java.lang.String[] | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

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
### getCalendarExpansionMax() {#getCalendarExpansionMax--}
```
public final Integer getCalendarExpansionMax()
```


Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно.

**Returns:**
java.lang.Integer
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGroupExpansionMax() {#getGroupExpansionMax--}
```
public final Integer getGroupExpansionMax()
```


Максимальное количество идентификаторов календарей, предоставляемых для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой количество участников превышает это значение.

**Returns:**
java.lang.Integer
### getItems() {#getItems--}
```
public final List<String> getItems()
```


Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы.

**Returns:**
java.util.List<java.lang.String>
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
### getTimeZone() {#getTimeZone--}
```
public final String getTimeZone()
```


Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC.

**Returns:**
java.lang.String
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




### setCalendarExpansionMax(Integer value) {#setCalendarExpansionMax-java.lang.Integer-}
```
public final void setCalendarExpansionMax(Integer value)
```


Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.Integer |  |

### setGroupExpansionMax(Integer value) {#setGroupExpansionMax-java.lang.Integer-}
```
public final void setGroupExpansionMax(Integer value)
```


Максимальное количество идентификаторов календарей, предоставляемых для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой количество участников превышает это значение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.Integer |  |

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

### setTimeZone(String value) {#setTimeZone-java.lang.String-}
```
public final void setTimeZone(String value)
```


Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC.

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

