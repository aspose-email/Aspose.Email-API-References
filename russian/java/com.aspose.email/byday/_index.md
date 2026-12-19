---
title: "ByDay"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет N‑ое вхождение или все вхождения указанного дня недели."
type: docs
weight: 88
url: /ru/java/com.aspose.email/byday/
---

**Inheritance:**
java.lang.Object
```
public class ByDay
```

Представляет N‑е вхождение (или все вхождения) указанного дня недели.

--------------------



Соответствует одному дню недели, указанному в части BYDAY правила повторения.

 

Можно использовать в ежемесячном или ежегодном правиле повторения для указания N‑го вхождения (или всех вхождений) указанного дня недели в месяце или году.

 

BYDAY=MO представляет все понедельники месяца или года. Чтобы представить все вхождения, установите NthOccurrence в 0.

 

BYDAY=2MO представляет второй понедельник в месяце или году.

 

BYDAY=-1MO представляет последний понедельник месяца или года.


## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ByDay(int dayOfWeek)](#ByDay-int-) | Инициализирует новый экземпляр класса ByDay. |
| [ByDay(int nthOccurrence, int dayOfWeek)](#ByDay-int-int-) | Инициализирует новый экземпляр класса ByDay. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | Определяет, равен ли указанный Object текущему Object. |
| [getClass()](#getClass--) |  |
| [getDayOfWeek()](#getDayOfWeek--) | Получает или задает день недели. |
| [getNthOccurrence()](#getNthOccurrence--) | Получает или задает n-ое вхождение дня недели. |
| [hashCode()](#hashCode--) | GetHashCode возвращает хеш-функцию для этого объекта. |
| [isAllOccurrences()](#isAllOccurrences--) | Возвращает True, когда NthOccurrence равно нулю (что означает все вхождения этого дня недели). |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDayOfWeek(int value)](#setDayOfWeek-int-) | Получает или задает день недели. |
| [setNthOccurrence(int value)](#setNthOccurrence-int-) | Получает или задает n-ое вхождение дня недели. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ByDay(int dayOfWeek) {#ByDay-int-}
```
public ByDay(int dayOfWeek)
```


Инициализирует новый экземпляр класса ByDay.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dayOfWeek | int | День недели. |

### ByDay(int nthOccurrence, int dayOfWeek) {#ByDay-int-int-}
```
public ByDay(int nthOccurrence, int dayOfWeek)
```


Инициализирует новый экземпляр класса ByDay.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| nthOccurrence | int | n-ое вхождение дня недели. |
| dayOfWeek | int | День недели. |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Определяет, равен ли указанный Object текущему Object.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект Object для сравнения с текущим Object. |

**Returns:**
boolean - Возвращает логическое значение, указывающее, равен ли переданный объект obj этому.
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


Получает или задает день недели.

**Returns:**
int
### getNthOccurrence() {#getNthOccurrence--}
```
public final int getNthOccurrence()
```


Получает или задает n-ое вхождение дня недели.

--------------------



Допустимый диапазон для этого свойства — от -53 до 53.

 

Положительные значения представляют Nth вхождение с начала периода, например NthOccurrence = 1 представляет первое вхождение дня недели.

 

Отрицательные значения представляют Nth вхождение с конца периода, например NthOccurrence = -1 представляет последнее вхождение дня недели.

 

Когда NthOccurrence равно нулю, он представляет все вхождения указанного дня недели. Например, BYDAY=MO имеет NthOccurrence ноль и представляет все понедельники в наборе.



**Returns:**
int
### hashCode() {#hashCode--}
```
public int hashCode()
```


GetHashCode возвращает хеш-функцию для этого объекта.

**Returns:**
int - Возвращает хеш-функцию для этого объекта.
### isAllOccurrences() {#isAllOccurrences--}
```
public final boolean isAllOccurrences()
```


Возвращает True, когда NthOccurrence равно нулю (что означает все вхождения этого дня недели).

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




### setDayOfWeek(int value) {#setDayOfWeek-int-}
```
public final void setDayOfWeek(int value)
```


Получает или задает день недели.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setNthOccurrence(int value) {#setNthOccurrence-int-}
```
public final void setNthOccurrence(int value)
```


Получает или задает n-ое вхождение дня недели.

--------------------



Допустимый диапазон для этого свойства — от -53 до 53.

 

Положительные значения представляют Nth вхождение с начала периода, например NthOccurrence = 1 представляет первое вхождение дня недели.

 

Отрицательные значения представляют Nth вхождение с конца периода, например NthOccurrence = -1 представляет последнее вхождение дня недели.

 

Когда NthOccurrence равно нулю, он представляет все вхождения указанного дня недели. Например, BYDAY=MO имеет NthOccurrence ноль и представляет все понедельники в наборе.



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

