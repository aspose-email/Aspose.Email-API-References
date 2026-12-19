---
title: "SequenceSetField"
second_title: "Aspose.Email for Java API Reference"
description: "Определяет набор значений для выбранного поля поиска."
type: docs
weight: 665
url: /ru/java/com.aspose.email/sequencesetfield/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.QueryField](../../com.aspose.email/queryfield)
```
public class SequenceSetField extends QueryField
```

Определяет набор значений для выбранного поля поиска.
## Методы

| Метод | Описание |
| --- | --- |
| [add(SequenceSetBaseValue value)](#add-com.aspose.email.SequenceSetBaseValue-) | Добавляет значение для поиска. |
| [createQuery()](#createQuery--) | Создаёт ключ поиска. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getValues()](#getValues--) | Получает значения для поиска |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | Возвращает строку, представляющую экземпляр объекта. |
| [to_MailQuery(SequenceSetField seqSetField)](#to-MailQuery-com.aspose.email.SequenceSetField-) | Создаёт ключ поиска. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### add(SequenceSetBaseValue value) {#add-com.aspose.email.SequenceSetBaseValue-}
```
public final void add(SequenceSetBaseValue value)
```


Добавляет значение для поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [SequenceSetBaseValue](../../com.aspose.email/sequencesetbasevalue) | Значение для поиска |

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
### getValues() {#getValues--}
```
public final SequenceSetBaseValue[] getValues()
```


Получает значения для поиска

**Returns:**
com.aspose.email.SequenceSetBaseValue[]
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
### to_MailQuery(SequenceSetField seqSetField) {#to-MailQuery-com.aspose.email.SequenceSetField-}
```
public static MailQuery to_MailQuery(SequenceSetField seqSetField)
```


Создаёт ключ поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| seqSetField | [SequenceSetField](../../com.aspose.email/sequencesetfield) | Экземпляр объекта SequenceSet |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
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

