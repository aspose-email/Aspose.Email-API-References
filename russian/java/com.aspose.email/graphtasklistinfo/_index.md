---
title: "GraphTaskListInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет информацию о TaskList."
type: docs
weight: 301
url: /ru/java/com.aspose.email/graphtasklistinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseRestObject](../../com.aspose.email/baserestobject)
```
public class GraphTaskListInfo extends BaseRestObject
```

Представляет информацию о TaskList.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDisplayName()](#getDisplayName--) | Получает или задает имя TaskList. |
| [getItemId()](#getItemId--) | Идентификатор списка задач, уникальный в почтовом ящике пользователя. |
| [getProperties()](#getProperties--) | Получает свойства mapi. |
| [getWellknownName()](#getWellknownName--) | Свойство, указывающее имя списка, если данный список является известным. |
| [hashCode()](#hashCode--) |  |
| [isOwner()](#isOwner--) | True, если пользователь является владельцем указанного списка задач. |
| [isShared()](#isShared--) | True, если список задач общедоступен для других пользователей. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | Получает или задает имя TaskList. |
| [setOwner(boolean value)](#setOwner-boolean-) | True, если пользователь является владельцем указанного списка задач. |
| [setShared(boolean value)](#setShared-boolean-) | True, если список задач общедоступен для других пользователей. |
| [setWellknownName(int value)](#setWellknownName-int-) | Свойство, указывающее имя списка, если данный список является известным. |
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
### getDisplayName() {#getDisplayName--}
```
public String getDisplayName()
```


Получает или задает имя TaskList.

**Returns:**
java.lang.String
### getItemId() {#getItemId--}
```
public String getItemId()
```


Идентификатор списка задач, уникальный в почтовом ящике пользователя.

Значение: строка идентификатора записи.

**Returns:**
java.lang.String
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


Получает свойства mapi.

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getWellknownName() {#getWellknownName--}
```
public final int getWellknownName()
```


Свойство, указывающее имя списка, если данный список является известным. Возможные значения: none, defaultList, flaggedEmails, unknownFutureValue.

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isOwner() {#isOwner--}
```
public final boolean isOwner()
```


True, если пользователь является владельцем указанного списка задач.

**Returns:**
boolean
### isShared() {#isShared--}
```
public final boolean isShared()
```


True, если список задач общедоступен для других пользователей.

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




### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public void setDisplayName(String value)
```


Получает или задает имя TaskList.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setOwner(boolean value) {#setOwner-boolean-}
```
public final void setOwner(boolean value)
```


True, если пользователь является владельцем указанного списка задач.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setShared(boolean value) {#setShared-boolean-}
```
public final void setShared(boolean value)
```


True, если список задач общедоступен для других пользователей.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setWellknownName(int value) {#setWellknownName-int-}
```
public final void setWellknownName(int value)
```


Свойство, указывающее имя списка, если данный список является известным. Возможные значения: none, defaultList, flaggedEmails, unknownFutureValue.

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

