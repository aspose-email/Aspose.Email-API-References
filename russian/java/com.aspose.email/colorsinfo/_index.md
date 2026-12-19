---
title: "ColorsInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Содержит определение цветов для календарей и событий"
type: docs
weight: 109
url: /ru/java/com.aspose.email/colorsinfo/
---

**Inheritance:**
java.lang.Object
```
public class ColorsInfo
```

Содержит определение цветов для календарей и событий
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ColorsInfo()](#ColorsInfo--) | Инициализирует новый экземпляр класса ColorsInfo. |
| [ColorsInfo(Date updated, System.Collections.Generic.Dictionary<String,Colors> calendar, System.Collections.Generic.Dictionary<String,Colors> evnt)](#ColorsInfo-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--) | Инициализирует новый экземпляр класса ColorsInfo. |
## Поля

| Поле | Описание |
| --- | --- |
| [KIND](#KIND) | Тип ресурса 'calendar\#colors'. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendar()](#getCalendar--) | Палитра цветов календаря, отображающая идентификатор цвета на его определение. |
| [getClass()](#getClass--) |  |
| [getEvent()](#getEvent--) | Палитра цветов события, отображающая идентификатор цвета на его определение. |
| [getUpdated()](#getUpdated--) | Время последнего изменения палитры цветов. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setUpdated(Date value)](#setUpdated-java.util.Date-) | Время последнего изменения палитры цветов. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ColorsInfo() {#ColorsInfo--}
```
public ColorsInfo()
```


Инициализирует новый экземпляр класса ColorsInfo.

### ColorsInfo(Date updated, System.Collections.Generic.Dictionary<String,Colors> calendar, System.Collections.Generic.Dictionary<String,Colors> evnt) {#ColorsInfo-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--}
```
public ColorsInfo(Date updated, System.Collections.Generic.Dictionary<String,Colors> calendar, System.Collections.Generic.Dictionary<String,Colors> evnt)
```


Инициализирует новый экземпляр класса ColorsInfo.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| обновлено | java.util.Date | Время последнего изменения палитры цветов. |
| календарь | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors> | Палитра цветов календаря, отображающая идентификатор цвета на его определение. |
| evnt | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors> | Палитра цветов события, отображающая идентификатор цвета на его определение. |

### KIND {#KIND}
```
public static final String KIND
```


Тип ресурса 'calendar\#colors'.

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
### getCalendar() {#getCalendar--}
```
public final System.Collections.Generic.Dictionary<String,Colors> getCalendar()
```


Палитра цветов календаря, отображающая идентификатор цвета на его определение. Ресурс 'calendarListEntry' ссылается на один из этих идентификаторов цветов в его поле 'color'.

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors>
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEvent() {#getEvent--}
```
public final System.Collections.Generic.Dictionary<String,Colors> getEvent()
```


Палитра цветов событий, отображающая идентификатор цвета на его определение. Ресурс 'event' может ссылаться на один из этих идентификаторов цветов в его поле 'color'.

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors>
### getUpdated() {#getUpdated--}
```
public final Date getUpdated()
```


Время последнего изменения палитры цветов.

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




### setUpdated(Date value) {#setUpdated-java.util.Date-}
```
public final void setUpdated(Date value)
```


Время последнего изменения палитры цветов.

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

