---
title: "OutlookCategory"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет категорию, по которой пользователь может группировать элементы Outlook, такие как сообщения и события."
type: docs
weight: 577
url: /ru/java/com.aspose.email/outlookcategory/
---

**Inheritance:**
java.lang.Object
```
public class OutlookCategory
```

Представляет категорию, с помощью которой пользователь может группировать элементы Outlook, такие как сообщения и события. Пользователь определяет категории в мастер‑списке и может применять одну или несколько этих пользовательских категорий к элементу. https://docs.microsoft.com/en-us/graph/api/resources/outlookcategory?view=graph-rest-1.0
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [OutlookCategory()](#OutlookCategory--) | Инициализирует новый экземпляр класса [OutlookCategory](../../com.aspose.email/outlookcategory). |
| [OutlookCategory(String displayName, int preset)](#OutlookCategory-java.lang.String-int-) | Инициализирует новый экземпляр класса [OutlookCategory](../../com.aspose.email/outlookcategory). |
| [OutlookCategory(String itemId, String displayName, int preset)](#OutlookCategory-java.lang.String-java.lang.String-int-) | Инициализирует новый экземпляр класса [OutlookCategory](../../com.aspose.email/outlookcategory). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | Строковое представление предустановленной константы цвета, характеризующей категорию и сопоставляемой с одним из 25 предопределённых цветов. |
| [getDisplayName()](#getDisplayName--) | Уникальное имя, идентифицирующее категорию в почтовом ящике пользователя. |
| [getId()](#getId--) | Идентификатор категории |
| [getPreset()](#getPreset--) | Предустановленная константа цвета, характеризующая категорию и сопоставляемая с одним из 25 предопределённых цветов. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setColor(String value)](#setColor-java.lang.String-) | Строковое представление предустановленной константы цвета, характеризующей категорию и сопоставляемой с одним из 25 предопределённых цветов. |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | Уникальное имя, идентифицирующее категорию в почтовом ящике пользователя. |
| [setId(String value)](#setId-java.lang.String-) | Идентификатор категории |
| [setPreset(int value)](#setPreset-int-) | Предустановленная константа цвета, характеризующая категорию и сопоставляемая с одним из 25 предопределённых цветов. |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### OutlookCategory() {#OutlookCategory--}
```
public OutlookCategory()
```


Инициализирует новый экземпляр класса [OutlookCategory](../../com.aspose.email/outlookcategory).

### OutlookCategory(String displayName, int preset) {#OutlookCategory-java.lang.String-int-}
```
public OutlookCategory(String displayName, int preset)
```


Инициализирует новый экземпляр класса [OutlookCategory](../../com.aspose.email/outlookcategory).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| displayName | java.lang.String | Уникальное имя, идентифицирующее категорию в почтовом ящике пользователя. |
| предустановка | int | предустановленная константа цвета, характеризующая категорию и сопоставляемая с одним из 25 предопределённых цветов. |

### OutlookCategory(String itemId, String displayName, int preset) {#OutlookCategory-java.lang.String-java.lang.String-int-}
```
public OutlookCategory(String itemId, String displayName, int preset)
```


Инициализирует новый экземпляр класса [OutlookCategory](../../com.aspose.email/outlookcategory).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | java.lang.String | Идентификатор элемента |
| displayName | java.lang.String | Уникальное имя, идентифицирующее категорию в почтовом ящике пользователя. |
| предустановка | int | предустановленная константа цвета, характеризующая категорию и сопоставляемая с одним из 25 предопределённых цветов. |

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
### getColor() {#getColor--}
```
public final String getColor()
```


Строковое представление предустановленной константы цвета, характеризующей категорию и сопоставляемой с одним из 25 предопределённых цветов. Возможные значения цвета — предустановленные константы, такие как None, preset0 и preset1. Каждая предустановленная константа дополнительно сопоставляется с цветом; фактический цвет зависит от клиента Outlook, в котором отображаются категории.

**Returns:**
java.lang.String
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


Уникальное имя, которое идентифицирует категорию в почтовом ящике пользователя. После создания категории имя изменить нельзя.

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


Идентификатор категории

**Returns:**
java.lang.String
### getPreset() {#getPreset--}
```
public final int getPreset()
```


Предустановленная константа цвета, характеризующая категорию, и сопоставленная с одним из 25 предопределённых цветов. Каждая предустановленная константа далее сопоставляется с цветом; фактический цвет зависит от клиента Outlook, в котором отображаются категории.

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




### setColor(String value) {#setColor-java.lang.String-}
```
public final void setColor(String value)
```


Строковое представление предустановленной константы цвета, характеризующей категорию и сопоставляемой с одним из 25 предопределённых цветов. Возможные значения цвета — предустановленные константы, такие как None, preset0 и preset1. Каждая предустановленная константа дополнительно сопоставляется с цветом; фактический цвет зависит от клиента Outlook, в котором отображаются категории.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


Уникальное имя, которое идентифицирует категорию в почтовом ящике пользователя. После создания категории имя изменить нельзя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setId(String value) {#setId-java.lang.String-}
```
public final void setId(String value)
```


Идентификатор категории

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPreset(int value) {#setPreset-int-}
```
public final void setPreset(int value)
```


Предустановленная константа цвета, характеризующая категорию, и сопоставленная с одним из 25 предопределённых цветов. Каждая предустановленная константа далее сопоставляется с цветом; фактический цвет зависит от клиента Outlook, в котором отображаются категории.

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

