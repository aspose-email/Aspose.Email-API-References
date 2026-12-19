---
title: "TaskRegeneratingPattern"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет восстанавливающий шаблон повторения, который указывает, через сколько дней, недель, месяцев или лет после завершения текущей задачи будет наступать следующее событие."
type: docs
weight: 702
url: /ru/java/com.aspose.email/taskregeneratingpattern/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.RecurrencePattern](../../com.aspose.email/recurrencepattern)
```
public final class TaskRegeneratingPattern extends RecurrencePattern
```

Представляет восстанавливающийся шаблон повторения, указывающий, через сколько дней, недель, месяцев или лет после завершения текущей задачи должно наступить следующее повторение.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [TaskRegeneratingPattern(int type, int interval)](#TaskRegeneratingPattern-int-int-) | Инициализирует новый экземпляр класса [TaskRegeneratingPattern](../../com.aspose.email/taskregeneratingpattern). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEndDate()](#getEndDate--) | Получает или задает конечную дату. |
| [getInterval()](#getInterval--) | Получает или задает количество единиц повторения. |
| [getOccurs()](#getOccurs--) | Получает или задает количество повторений шаблона повторения. |
| [getRegeneratingType()](#getRegeneratingType--) | Получает или задает тип восстанавливающего шаблона. |
| [getWeekStart()](#getWeekStart--) | Получает или задает начало недели. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | Получает или задает конечную дату. |
| [setInterval(int value)](#setInterval-int-) | Получает или задает количество единиц повторения. |
| [setOccurs(int value)](#setOccurs-int-) | Получает или задает количество повторений шаблона повторения. |
| [setRegeneratingType(int value)](#setRegeneratingType-int-) | Получает или задает тип восстанавливающего шаблона. |
| [setWeekStart(int value)](#setWeekStart-int-) | Получает или задает начало недели. |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [to_RecurrencePattern(String value)](#to-RecurrencePattern-java.lang.String-) | Преобразует строковое представление шаблона повторения в формате ICalendar в объект |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TaskRegeneratingPattern(int type, int interval) {#TaskRegeneratingPattern-int-int-}
```
public TaskRegeneratingPattern(int type, int interval)
```


Инициализирует новый экземпляр класса [TaskRegeneratingPattern](../../com.aspose.email/taskregeneratingpattern).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| тип | int | Указывает тип восстанавливающего шаблона. |
| интервал | int | Указывает, через сколько дней, недель, месяцев или лет после завершения текущей задачи будет наступать следующее событие. |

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
### getEndDate() {#getEndDate--}
```
public final Date getEndDate()
```


Получает или задает конечную дату.

Значение: конечная дата.

**Returns:**
java.util.Date
### getInterval() {#getInterval--}
```
public final int getInterval()
```


Получает или задает количество единиц повторения.

Значение: количество единиц повторения.

**Returns:**
int
### getOccurs() {#getOccurs--}
```
public final int getOccurs()
```


Получает или задает количество повторений шаблона повторения.

Значение: количество повторений.

**Returns:**
int
### getRegeneratingType() {#getRegeneratingType--}
```
public final int getRegeneratingType()
```


Получает или задает тип восстанавливающего шаблона.

**Returns:**
int
### getWeekStart() {#getWeekStart--}
```
public final int getWeekStart()
```


Получает или задает начало недели.

Значение: начало недели.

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




### setEndDate(Date value) {#setEndDate-java.util.Date-}
```
public final void setEndDate(Date value)
```


Получает или задает конечную дату.

Значение: конечная дата.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setInterval(int value) {#setInterval-int-}
```
public final void setInterval(int value)
```


Получает или задает количество единиц повторения.

Значение: количество единиц повторения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setOccurs(int value) {#setOccurs-int-}
```
public final void setOccurs(int value)
```


Получает или задает количество повторений шаблона повторения.

Значение: количество повторений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setRegeneratingType(int value) {#setRegeneratingType-int-}
```
public final void setRegeneratingType(int value)
```


Получает или задает тип восстанавливающего шаблона.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setWeekStart(int value) {#setWeekStart-int-}
```
public final void setWeekStart(int value)
```


Получает или задает начало недели.

Значение: начало недели.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую текущий объект.

**Returns:**
java.lang.String - Строка, представляющая текущий объект.
### to_RecurrencePattern(String value) {#to-RecurrencePattern-java.lang.String-}
```
public static RecurrencePattern to_RecurrencePattern(String value)
```


Преобразует строковое представление шаблона повторения в формате ICalendar в объект

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Возвращает объект RecurrencePattern |

**Returns:**
[RecurrencePattern](../../com.aspose.email/recurrencepattern)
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

