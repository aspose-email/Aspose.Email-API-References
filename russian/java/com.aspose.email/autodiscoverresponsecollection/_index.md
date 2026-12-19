---
title: "AutodiscoverResponseCollection"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет коллекцию ответов на вызов сервиса Autodiscover."
type: docs
weight: 74
url: /ru/java/com.aspose.email/autodiscoverresponsecollection/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AutodiscoverResponse](../../com.aspose.email/autodiscoverresponse)

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable
```
public abstract class AutodiscoverResponseCollection<TResponse> extends AutodiscoverResponse implements System.Collections.Generic.IGenericEnumerable<TResponse>
```

Представляет коллекцию ответов на вызов сервиса Autodiscover.

TResponse : Тип ответов в коллекции.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Возвращает количество ответов в коллекции. |
| [getErrorCode()](#getErrorCode--) | Возвращает код ошибки, возвращённый сервисом. |
| [getErrorMessage()](#getErrorMessage--) | Возвращает сообщение об ошибке, возвращённое сервисом. |
| [get_Item(int index)](#get-Item-int-) | Возвращает ответ по указанному индексу. |
| [hashCode()](#hashCode--) |  |
| [iterator()](#iterator--) | Возвращает перечислитель, который перебирает элементы коллекции. |
| [iterator_()](#iterator---) | Возвращает перечислитель, который перебирает элементы коллекции. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getCount() {#getCount--}
```
public final int getCount()
```


Возвращает количество ответов в коллекции.

**Returns:**
int
### getErrorCode() {#getErrorCode--}
```
public final int getErrorCode()
```


Возвращает код ошибки, возвращённый сервисом.

**Returns:**
int
### getErrorMessage() {#getErrorMessage--}
```
public final String getErrorMessage()
```


Возвращает сообщение об ошибке, возвращённое сервисом.

Значение: Сообщение об ошибке.

**Returns:**
java.lang.String
### get_Item(int index) {#get-Item-int-}
```
public final TResponse get_Item(int index)
```


Возвращает ответ по указанному индексу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| index | int | Индекс. |

**Returns:**
TResponse
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<TResponse> iterator()
```


Возвращает перечислитель, который перебирает элементы коллекции.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<TResponse> - Перечислитель для коллекции.
### iterator_() {#iterator---}
```
public final System.Collections.IEnumerator iterator_()
```


Возвращает перечислитель, который перебирает элементы коллекции.

**Returns:**
com.aspose.ms.System.Collections.IEnumerator - Перечислитель для коллекции.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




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

