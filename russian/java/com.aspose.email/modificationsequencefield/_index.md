---
title: "ModificationSequenceField"
second_title: "Aspose.Email for Java API Reference"
description: "Определяет набор значений для выбранного поля поиска."
type: docs
weight: 548
url: /ru/java/com.aspose.email/modificationsequencefield/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.QueryField](../../com.aspose.email/queryfield)
```
public class ModificationSequenceField extends QueryField
```

Определяет набор значений для выбранного поля поиска.
## Методы

| Метод | Описание |
| --- | --- |
| [createQuery()](#createQuery--) | Создаёт ключ поиска. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModificationSequence()](#getModificationSequence--) | Получает значения для поиска |
| [greaterOrEqualTo(long modificationSequence)](#greaterOrEqualTo-long-) | Устанавливает значение для поиска сообщений, у которых последовательность модификаций больше или равна этому значению. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | Возвращает строку, представляющую экземпляр объекта. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### createQuery() {#createQuery--}
```
public final MailQuery createQuery()
```


Создаёт ключ поиска.

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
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
### getModificationSequence() {#getModificationSequence--}
```
public final long getModificationSequence()
```


Получает значения для поиска

**Returns:**
long
### greaterOrEqualTo(long modificationSequence) {#greaterOrEqualTo-long-}
```
public final void greaterOrEqualTo(long modificationSequence)
```


Устанавливает значение для поиска сообщений, у которых последовательность модификаций больше или равна этому значению.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| modificationSequence | long | Значение для поиска |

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


Возвращает строку, представляющую экземпляр объекта.

**Returns:**
java.lang.String — возвращает строку, представляющую экземпляр объекта.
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

