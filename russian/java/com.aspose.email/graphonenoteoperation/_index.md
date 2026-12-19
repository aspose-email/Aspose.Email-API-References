---
title: "GraphOnenoteOperation"
second_title: "Aspose.Email for Java API Reference"
description: "Статус некоторых длительных операций OneNote."
type: docs
weight: 298
url: /ru/java/com.aspose.email/graphonenoteoperation/
---

**Inheritance:**
java.lang.Object
```
public class GraphOnenoteOperation
```

Статус некоторых длительных операций OneNote.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [GraphOnenoteOperation()](#GraphOnenoteOperation--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCreatedDateTime()](#getCreatedDateTime--) | Время начала операции. |
| [getError()](#getError--) | Ошибка, возвращаемая операцией. |
| [getId()](#getId--) | Идентификатор операции. |
| [getLastActionDateTime()](#getLastActionDateTime--) | Время последнего действия операции. |
| [getPercentComplete()](#getPercentComplete--) | Процент завершения операции, если операция всё ещё находится в состоянии выполнения |
| [getResourceId()](#getResourceId--) | Идентификатор ресурса. |
| [getResourceLocation()](#getResourceLocation--) | URI ресурса объекта. |
| [getStatus()](#getStatus--) | Текущий статус операции: notstarted, running, completed, failed |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphOnenoteOperation() {#GraphOnenoteOperation--}
```
public GraphOnenoteOperation()
```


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
### getCreatedDateTime() {#getCreatedDateTime--}
```
public final System.DateTimeOffset getCreatedDateTime()
```


Время начала операции.

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getError() {#getError--}
```
public final String getError()
```


Ошибка, возвращаемая операцией.

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


Идентификатор операции. Только для чтения.

**Returns:**
java.lang.String
### getLastActionDateTime() {#getLastActionDateTime--}
```
public final System.DateTimeOffset getLastActionDateTime()
```


Время последнего действия операции.

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getPercentComplete() {#getPercentComplete--}
```
public final String getPercentComplete()
```


Процент завершения операции, если операция всё ещё находится в состоянии выполнения

**Returns:**
java.lang.String
### getResourceId() {#getResourceId--}
```
public final String getResourceId()
```


Идентификатор ресурса.

**Returns:**
java.lang.String
### getResourceLocation() {#getResourceLocation--}
```
public final String getResourceLocation()
```


URI ресурса объекта. Например, URI ресурса скопированной страницы или раздела.

**Returns:**
java.lang.String
### getStatus() {#getStatus--}
```
public final String getStatus()
```


Текущий статус операции: notstarted, running, completed, failed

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

