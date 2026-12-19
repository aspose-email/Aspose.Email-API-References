---
title: "ReminderTrigger"
second_title: "Aspose.Email for Java API Reference"
description: "Указывает, когда сработает сигнал тревоги."
type: docs
weight: 632
url: /ru/java/com.aspose.email/remindertrigger/
---

**Inheritance:**
java.lang.Object
```
public class ReminderTrigger
```

Указывает, когда сработает сигнал тревоги.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ReminderTrigger(Date dateTime)](#ReminderTrigger-java.util.Date-) | Инициализирует новый экземпляр класса [ReminderTrigger](../../com.aspose.email/remindertrigger). |
| [ReminderTrigger(ReminderDuration duration, int related)](#ReminderTrigger-com.aspose.email.ReminderDuration-int-) | Инициализирует новый экземпляр класса [ReminderTrigger](../../com.aspose.email/remindertrigger). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDateTime()](#getDateTime--) | Триггер, установленный на абсолютную дату/время. |
| [getDuration()](#getDuration--) | Указывает относительное время для срабатывания сигнала тревоги. |
| [getRelated()](#getRelated--) | Укажите взаимосвязь срабатывания сигнала тревоги относительно начала или окончания события. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDateTime(Date value)](#setDateTime-java.util.Date-) | Триггер, установленный на абсолютную дату/время. |
| [setDuration(ReminderDuration value)](#setDuration-com.aspose.email.ReminderDuration-) | Указывает относительное время для срабатывания сигнала тревоги. |
| [setRelated(int value)](#setRelated-int-) | Укажите взаимосвязь срабатывания сигнала тревоги относительно начала или окончания события. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ReminderTrigger(Date dateTime) {#ReminderTrigger-java.util.Date-}
```
public ReminderTrigger(Date dateTime)
```


Инициализирует новый экземпляр класса [ReminderTrigger](../../com.aspose.email/remindertrigger).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dateTime | java.util.Date | Абсолютное значение DateTime. |

### ReminderTrigger(ReminderDuration duration, int related) {#ReminderTrigger-com.aspose.email.ReminderDuration-int-}
```
public ReminderTrigger(ReminderDuration duration, int related)
```


Инициализирует новый экземпляр класса [ReminderTrigger](../../com.aspose.email/remindertrigger).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| duration | [ReminderDuration](../../com.aspose.email/reminderduration) | Указать относительное время для срабатывания сигнала тревоги. |
| связано | int | Указать связь срабатывания сигнала тревоги относительно начала или окончания события. |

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
### getDateTime() {#getDateTime--}
```
public final Date getDateTime()
```


Триггер, установленный на абсолютную дату/время.

**Returns:**
java.util.Date
### getDuration() {#getDuration--}
```
public final ReminderDuration getDuration()
```


Указывает относительное время для срабатывания сигнала тревоги.

**Returns:**
[ReminderDuration](../../com.aspose.email/reminderduration)
### getRelated() {#getRelated--}
```
public final int getRelated()
```


Укажите взаимосвязь срабатывания сигнала тревоги относительно начала или окончания события.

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




### setDateTime(Date value) {#setDateTime-java.util.Date-}
```
public final void setDateTime(Date value)
```


Триггер, установленный на абсолютную дату/время.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setDuration(ReminderDuration value) {#setDuration-com.aspose.email.ReminderDuration-}
```
public final void setDuration(ReminderDuration value)
```


Указывает относительное время для срабатывания сигнала тревоги.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ReminderDuration](../../com.aspose.email/reminderduration) |  |

### setRelated(int value) {#setRelated-int-}
```
public final void setRelated(int value)
```


Укажите взаимосвязь срабатывания сигнала тревоги относительно начала или окончания события.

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

