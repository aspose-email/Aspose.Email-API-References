---
title: "GraphIdentity"
second_title: "Aspose.Email for Java API Reference"
description: "... Ресурс Identity представляет собой идентичность актёра."
type: docs
weight: 289
url: /ru/java/com.aspose.email/graphidentity/
---

**Inheritance:**
java.lang.Object
```
public class GraphIdentity
```

[...][] The Identity resource represents an identity of an actor. For example, an actor can be a user, device, or application.


[...]: https://docs.microsoft.com/en-us/graph/api/resources/identity?view=graph-rest-1.0
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [GraphIdentity()](#GraphIdentity--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDisplayName()](#getDisplayName--) | Отображаемое имя идентичности. |
| [getId()](#getId--) | Уникальный идентификатор идентичности. |
| [getThumbnails()](#getThumbnails--) | Ресурс ThumbnailSet представляет собой коллекцию миниатюрных ресурсов, упорядоченную по ключу. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | Отображаемое имя идентичности. |
| [setId(String value)](#setId-java.lang.String-) | Уникальный идентификатор идентичности. |
| [setThumbnails(GraphThumbnailSet value)](#setThumbnails-com.aspose.email.GraphThumbnailSet-) | Ресурс ThumbnailSet представляет собой коллекцию миниатюрных ресурсов, упорядоченную по ключу. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphIdentity() {#GraphIdentity--}
```
public GraphIdentity()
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
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


Отображаемое имя идентичности. Обратите внимание, что оно может быть недоступно или устареть. Например, если пользователь изменит своё отображаемое имя, API может отобразить новое значение в последующем ответе, но элементы, связанные с пользователем, не будут отмечены как изменённые при использовании delta.

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


Уникальный идентификатор идентичности.

**Returns:**
java.lang.String
### getThumbnails() {#getThumbnails--}
```
public final GraphThumbnailSet getThumbnails()
```


Ресурс ThumbnailSet представляет собой коллекцию миниатюрных ресурсов, упорядоченную по ключу.

**Returns:**
[GraphThumbnailSet](../../com.aspose.email/graphthumbnailset)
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




### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


Отображаемое имя идентичности. Обратите внимание, что оно может быть недоступно или устареть. Например, если пользователь изменит своё отображаемое имя, API может отобразить новое значение в последующем ответе, но элементы, связанные с пользователем, не будут отмечены как изменённые при использовании delta.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setId(String value) {#setId-java.lang.String-}
```
public final void setId(String value)
```


Уникальный идентификатор идентичности.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setThumbnails(GraphThumbnailSet value) {#setThumbnails-com.aspose.email.GraphThumbnailSet-}
```
public final void setThumbnails(GraphThumbnailSet value)
```


Ресурс ThumbnailSet представляет собой коллекцию миниатюрных ресурсов, упорядоченную по ключу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [GraphThumbnailSet](../../com.aspose.email/graphthumbnailset) |  |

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

