---
title: "PageInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Содержит информацию о полученной странице при использовании методов постраничного вывода."
type: docs
weight: 580
url: /ru/java/com.aspose.email/pageinfo/
---

**Inheritance:**
java.lang.Object
```
public class PageInfo
```

Содержит информацию о полученной странице при использовании методов постраничного вывода.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PageInfo(int itemsPerPage)](#PageInfo-int-) | Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo). |
| [PageInfo(int itemsPerPage, int offset)](#PageInfo-int-int-) | Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo). |
| [PageInfo(int totalCount, int itemsPerPage, int offset, boolean lastPage)](#PageInfo-int-int-int-boolean-) | Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo). |
| [PageInfo(int totalCount, int itemsPerPage, int offset, int absoluteOffset, boolean lastPage)](#PageInfo-int-int-int-int-boolean-) | Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAbsoluteOffset()](#getAbsoluteOffset--) | Получает дополнительное смещение, добавляемое к начальному индексу страницы |
| [getClass()](#getClass--) |  |
| [getItemsPerPage()](#getItemsPerPage--) | Количество элементов на странице |
| [getLastPage()](#getLastPage--) | Указывает, является ли текущая страница последней страницей в представлении. |
| [getNextPage()](#getNextPage--) | Информация о следующей странице или null, если текущая страница последняя. |
| [getPageOffset()](#getPageOffset--) | Получает смещение страницы. |
| [getTotalCount()](#getTotalCount--) | Получает общее количество элементов в представлении. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAbsoluteOffset(int value)](#setAbsoluteOffset-int-) | Получает дополнительное смещение, добавляемое к начальному индексу страницы |
| [setItemsPerPage(int value)](#setItemsPerPage-int-) | Количество элементов на странице |
| [setLastPage(boolean value)](#setLastPage-boolean-) | Указывает, является ли текущая страница последней страницей в представлении. |
| [setPageOffset(int value)](#setPageOffset-int-) | Получает смещение страницы. |
| [setTotalCount(int value)](#setTotalCount-int-) | Получает общее количество элементов в представлении. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PageInfo(int itemsPerPage) {#PageInfo-int-}
```
public PageInfo(int itemsPerPage)
```


Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | int | Количество элементов на странице |

### PageInfo(int itemsPerPage, int offset) {#PageInfo-int-int-}
```
public PageInfo(int itemsPerPage, int offset)
```


Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | int | Количество элементов на странице |
| offset | int | смещение в представлении страницы |

### PageInfo(int totalCount, int itemsPerPage, int offset, boolean lastPage) {#PageInfo-int-int-int-boolean-}
```
public PageInfo(int totalCount, int itemsPerPage, int offset, boolean lastPage)
```


Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| totalCount | int | общее количество элементов в представлении |
| itemsPerPage | int | Количество элементов на странице |
| offset | int | смещение в представлении страницы |
| lastPage | boolean | Указывает, является ли текущая страница последней страницей в представлении |

### PageInfo(int totalCount, int itemsPerPage, int offset, int absoluteOffset, boolean lastPage) {#PageInfo-int-int-int-int-boolean-}
```
public PageInfo(int totalCount, int itemsPerPage, int offset, int absoluteOffset, boolean lastPage)
```


Инициализирует новый экземпляр класса [PageInfo](../../com.aspose.email/pageinfo).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| totalCount | int | общее количество элементов в представлении |
| itemsPerPage | int |  |
| offset | int | смещение в представлении страницы |
| absoluteOffset | int |  |
| lastPage | boolean |  |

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
### getAbsoluteOffset() {#getAbsoluteOffset--}
```
public final int getAbsoluteOffset()
```


Получает дополнительное смещение, добавляемое к начальному индексу страницы

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getItemsPerPage() {#getItemsPerPage--}
```
public final int getItemsPerPage()
```


Количество элементов на странице

**Returns:**
int
### getLastPage() {#getLastPage--}
```
public final boolean getLastPage()
```


Указывает, является ли текущая страница последней страницей в представлении.

**Returns:**
boolean
### getNextPage() {#getNextPage--}
```
public PageInfo getNextPage()
```


Информация о следующей странице или null, если текущая страница последняя.

**Returns:**
[PageInfo](../../com.aspose.email/pageinfo)
### getPageOffset() {#getPageOffset--}
```
public final int getPageOffset()
```


Получает смещение страницы.

**Returns:**
int
### getTotalCount() {#getTotalCount--}
```
public final int getTotalCount()
```


Получает общее количество элементов в представлении.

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




### setAbsoluteOffset(int value) {#setAbsoluteOffset-int-}
```
public final void setAbsoluteOffset(int value)
```


Получает дополнительное смещение, добавляемое к начальному индексу страницы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setItemsPerPage(int value) {#setItemsPerPage-int-}
```
public final void setItemsPerPage(int value)
```


Количество элементов на странице

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setLastPage(boolean value) {#setLastPage-boolean-}
```
public final void setLastPage(boolean value)
```


Указывает, является ли текущая страница последней страницей в представлении.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setPageOffset(int value) {#setPageOffset-int-}
```
public final void setPageOffset(int value)
```


Получает смещение страницы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTotalCount(int value) {#setTotalCount-int-}
```
public final void setTotalCount(int value)
```


Получает общее количество элементов в представлении.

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

