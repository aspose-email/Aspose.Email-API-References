---
title: "ExchangeUserAvailability"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет информацию о доступности пользователя"
type: docs
weight: 232
url: /ru/java/com.aspose.email/exchangeuseravailability/
---

**Inheritance:**
java.lang.Object
```
public final class ExchangeUserAvailability
```

Представляет информацию о доступности пользователя
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ExchangeUserAvailability()](#ExchangeUserAvailability--) | Инициализирует новый экземпляр класса [ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendarAppointments()](#getCalendarAppointments--) | Получает встречи календаря пользователя. |
| [getClass()](#getClass--) |  |
| [getUser()](#getUser--) | Получает SMTP-адрес пользователя. |
| [getWorkingHours()](#getWorkingHours--) | Получает рабочие часы. |
| [getWorkingHours(Date date)](#getWorkingHours-java.util.Date-) | Получает рабочие часы за указанную дату с учётом часового пояса пользователя. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeUserAvailability() {#ExchangeUserAvailability--}
```
public ExchangeUserAvailability()
```


Инициализирует новый экземпляр класса [ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability).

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
### getCalendarAppointments() {#getCalendarAppointments--}
```
public final ExchangeCalendarEventCollection getCalendarAppointments()
```


Получает встречи календаря пользователя.

**Returns:**
[ExchangeCalendarEventCollection](../../com.aspose.email/exchangecalendareventcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getUser() {#getUser--}
```
public final String getUser()
```


Получает SMTP-адрес пользователя.

**Returns:**
java.lang.String
### getWorkingHours() {#getWorkingHours--}
```
public final ExchangeUserWorkingHoursCollection getWorkingHours()
```


Получает рабочие часы.

**Returns:**
[ExchangeUserWorkingHoursCollection](../../com.aspose.email/exchangeuserworkinghourscollection)
### getWorkingHours(Date date) {#getWorkingHours-java.util.Date-}
```
public final DateRange getWorkingHours(Date date)
```


Получает рабочие часы за указанную дату с учётом часового пояса пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| дата | java.util.Date | Дата, для которой необходимо получить информацию. |

**Returns:**
[DateRange](../../com.aspose.email/daterange) - A start and end time of the working day for the specified date.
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

