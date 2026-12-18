---
title: "MapiCalendarWeeklyRecurrencePattern"
second_title: "Aspose.Email for Android via Java API Reference"
description: "Представляет еженедельный шаблон повторения календаря mapi"
type: docs
weight: 231
url: /ru/androidjava/com.aspose.email/mapicalendarweeklyrecurrencepattern/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MapiCalendarRecurrencePattern](../../com.aspose.email/mapicalendarrecurrencepattern)
```
public final class MapiCalendarWeeklyRecurrencePattern extends MapiCalendarRecurrencePattern
```

Представляет еженедельный шаблон повторения календаря mapi
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MapiCalendarWeeklyRecurrencePattern()](#MapiCalendarWeeklyRecurrencePattern--) | Инициализирует новый экземпляр класса [MapiCalendarWeeklyRecurrencePattern](../../com.aspose.email/mapicalendarweeklyrecurrencepattern) |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendarType()](#getCalendarType--) | Получает или задает тип используемого календаря |
| [getClass()](#getClass--) |  |
| [getDayOfWeek()](#getDayOfWeek--) | Получает или задает дни недели, в которые происходит событие |
| [getDeletedInstanceDates()](#getDeletedInstanceDates--) | Массив дат, каждая из которых является исходной датой экземпляра либо удалённого экземпляра, либо изменённого экземпляра для этой повторяемости. |
| [getEndDate()](#getEndDate--) | Получает или задает дату окончания шаблона повторения элемента. |
| [getEndType()](#getEndType--) | Получает или задает тип завершения для повторения. |
| [getExceptions()](#getExceptions--) | Исключение указывает изменения в экземпляре повторяющейся серии. |
| [getFrequency()](#getFrequency--) | Получает или задает частоту повторяющейся серии. |
| [getModifiedInstanceDates()](#getModifiedInstanceDates--) | Массив дат, каждая из которых является датой изменённого экземпляра. |
| [getOccurrenceCount()](#getOccurrenceCount--) | Получает или задает количество повторений в повторении. |
| [getPatternType()](#getPatternType--) | Получает или задает тип шаблона повторения |
| [getPeriod()](#getPeriod--) | Получает или задает интервал (в неделях), с которым шаблон встречи повторяется |
| [getSlidingFlag()](#getSlidingFlag--) | Определяет, является ли шаблон скользящим или нет. |
| [getStartDate()](#getStartDate--) | Получает или задает дату начала шаблона повторения элемента. |
| [getWeekStartDay()](#getWeekStartDay--) | Получает или задает первый день календарной недели. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendarType(int value)](#setCalendarType-int-) | Получает или задает тип используемого календаря |
| [setDayOfWeek(int value)](#setDayOfWeek-int-) | Получает или задает дни недели, в которые происходит событие |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | Получает или задает дату окончания шаблона повторения элемента. |
| [setEndType(int value)](#setEndType-int-) | Получает или задает тип завершения для повторения. |
| [setOccurrenceCount(long value)](#setOccurrenceCount-long-) | Получает или задает количество повторений в повторении. |
| [setPatternType(int value)](#setPatternType-int-) | Получает или задает тип шаблона повторения |
| [setPeriod(long value)](#setPeriod-long-) | Получает или задает интервал (в неделях), с которым шаблон встречи повторяется |
| [setSlidingFlag(boolean value)](#setSlidingFlag-boolean-) | Определяет, является ли шаблон скользящим или нет. |
| [setStartDate(Date value)](#setStartDate-java.util.Date-) | Получает или задает дату начала шаблона повторения элемента. |
| [setWeekStartDay(int value)](#setWeekStartDay-int-) | Получает или задает первый день календарной недели. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MapiCalendarWeeklyRecurrencePattern() {#MapiCalendarWeeklyRecurrencePattern--}
```
public MapiCalendarWeeklyRecurrencePattern()
```


Инициализирует новый экземпляр класса [MapiCalendarWeeklyRecurrencePattern](../../com.aspose.email/mapicalendarweeklyrecurrencepattern)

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
### getCalendarType() {#getCalendarType--}
```
public final int getCalendarType()
```


Получает или задает тип используемого календаря

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDayOfWeek() {#getDayOfWeek--}
```
public final int getDayOfWeek()
```


Получает или задает дни недели, в которые происходит событие

**Returns:**
int
### getDeletedInstanceDates() {#getDeletedInstanceDates--}
```
public System.Collections.Generic.IGenericList<Date> getDeletedInstanceDates()
```


Массив дат, каждая из которых является исходной датой экземпляра либо удалённого экземпляра, либо изменённого экземпляра для этой повторяемости.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<java.util.Date>
### getEndDate() {#getEndDate--}
```
public final Date getEndDate()
```


Получает или задает дату окончания шаблона повторения элемента.

**Returns:**
java.util.Date
### getEndType() {#getEndType--}
```
public final int getEndType()
```


Получает или задает тип завершения для повторения.

**Returns:**
int
### getExceptions() {#getExceptions--}
```
public final System.Collections.Generic.IGenericList<MapiCalendarExceptionInfo> getExceptions()
```


Исключение указывает изменения в экземпляре повторяющейся серии.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiCalendarExceptionInfo>
### getFrequency() {#getFrequency--}
```
public int getFrequency()
```


Получает или задает частоту повторяющейся серии.

**Returns:**
int
### getModifiedInstanceDates() {#getModifiedInstanceDates--}
```
public System.Collections.Generic.IGenericList<Date> getModifiedInstanceDates()
```


Массив дат, каждая из которых является датой изменённого экземпляра.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<java.util.Date>
### getOccurrenceCount() {#getOccurrenceCount--}
```
public final long getOccurrenceCount()
```


Получает или задает количество повторений в повторении.

**Returns:**
long
### getPatternType() {#getPatternType--}
```
public final int getPatternType()
```


Получает или задает тип шаблона повторения

**Returns:**
int
### getPeriod() {#getPeriod--}
```
public long getPeriod()
```


Получает или задает интервал (в неделях), с которым шаблон встречи повторяется

**Returns:**
long
### getSlidingFlag() {#getSlidingFlag--}
```
public final boolean getSlidingFlag()
```


Определяет, является ли шаблон скользящим или нет.

**Returns:**
boolean
### getStartDate() {#getStartDate--}
```
public final Date getStartDate()
```


Получает или задает дату начала шаблона повторения элемента.

**Returns:**
java.util.Date
### getWeekStartDay() {#getWeekStartDay--}
```
public final int getWeekStartDay()
```


Получает или задает первый день календарной недели.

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




### setCalendarType(int value) {#setCalendarType-int-}
```
public final void setCalendarType(int value)
```


Получает или задает тип используемого календаря

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setDayOfWeek(int value) {#setDayOfWeek-int-}
```
public final void setDayOfWeek(int value)
```


Получает или задает дни недели, в которые происходит событие

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | value | int | Флаг атрибута [MapiCalendarDayOfWeek](../../com.aspose.email/mapicalendardayofweek). |

*For example:*
MapiCalendarDayOfWeek.Wednesday | MapiCalendarDayOfWeek.Thursday  |

### setEndDate(Date value) {#setEndDate-java.util.Date-}
```
public final void setEndDate(Date value)
```


Получает или задает дату окончания шаблона повторения элемента.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setEndType(int value) {#setEndType-int-}
```
public final void setEndType(int value)
```


Получает или задает тип завершения для повторения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setOccurrenceCount(long value) {#setOccurrenceCount-long-}
```
public final void setOccurrenceCount(long value)
```


Получает или задает количество повторений в повторении.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | long |  |

### setPatternType(int value) {#setPatternType-int-}
```
public final void setPatternType(int value)
```


Получает или задает тип шаблона повторения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setPeriod(long value) {#setPeriod-long-}
```
public void setPeriod(long value)
```


Получает или задает интервал (в неделях), с которым шаблон встречи повторяется

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | long |  |

### setSlidingFlag(boolean value) {#setSlidingFlag-boolean-}
```
public final void setSlidingFlag(boolean value)
```


Определяет, является ли шаблон скользящим или нет.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setStartDate(Date value) {#setStartDate-java.util.Date-}
```
public final void setStartDate(Date value)
```


Получает или задает дату начала шаблона повторения элемента.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setWeekStartDay(int value) {#setWeekStartDay-int-}
```
public final void setWeekStartDay(int value)
```


Получает или задает первый день календарной недели.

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

