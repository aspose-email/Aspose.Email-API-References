---
title: "PersonalStorageLoadOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Указывает дополнительные параметры при загрузке хранилища PST."
type: docs
weight: 586
url: /ru/java/com.aspose.email/personalstorageloadoptions/
---

**Inheritance:**
java.lang.Object
```
public class PersonalStorageLoadOptions
```

Указывает дополнительные параметры при загрузке хранилища PST.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PersonalStorageLoadOptions()](#PersonalStorageLoadOptions--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getLeaveStreamOpen()](#getLeaveStreamOpen--) | Оставлять поток открытым, когда PersonalStorage освобождается. |
| [getWritable()](#getWritable--) | Получает или задает значение, указывающее, доступен ли pst для записи. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setLeaveStreamOpen(boolean value)](#setLeaveStreamOpen-boolean-) | Оставлять поток открытым, когда PersonalStorage освобождается. |
| [setWritable(boolean value)](#setWritable-boolean-) | Получает или задает значение, указывающее, доступен ли pst для записи. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PersonalStorageLoadOptions() {#PersonalStorageLoadOptions--}
```
public PersonalStorageLoadOptions()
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
### getLeaveStreamOpen() {#getLeaveStreamOpen--}
```
public final boolean getLeaveStreamOpen()
```


Оставлять поток открытым при освобождении PersonalStorage. Должно всегда быть false, когда используется метод [PersonalStorage.fromFile(String,PersonalStorageLoadOptions)](../../com.aspose.email/personalstorage\#fromFile-String-PersonalStorageLoadOptions-). По умолчанию значение равно false.

**Returns:**
boolean
### getWritable() {#getWritable--}
```
public final boolean getWritable()
```


Получает или задает значение, указывающее, доступен ли pst для записи. По умолчанию значение равно true.

Значение:  true  если доступен для записи; иначе  false .

**Returns:**
boolean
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




### setLeaveStreamOpen(boolean value) {#setLeaveStreamOpen-boolean-}
```
public final void setLeaveStreamOpen(boolean value)
```


Оставлять поток открытым при освобождении PersonalStorage. Должно всегда быть false, когда используется метод [PersonalStorage.fromFile(String,PersonalStorageLoadOptions)](../../com.aspose.email/personalstorage\#fromFile-String-PersonalStorageLoadOptions-). По умолчанию значение равно false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setWritable(boolean value) {#setWritable-boolean-}
```
public final void setWritable(boolean value)
```


Получает или задает значение, указывающее, доступен ли pst для записи. По умолчанию значение равно true.

Значение:  true  если доступен для записи; иначе  false .

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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

