---
title: "AppointmentQueryBuilder"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет построитель поискового выражения, используемого протоколом Exchange."
type: docs
weight: 44
url: /ru/java/com.aspose.email/appointmentquerybuilder/
---

**Inheritance:**
java.lang.Object
```
public final class AppointmentQueryBuilder
```

Представляет построитель поискового выражения, используемого протоколом Exchange.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEnd()](#getEnd--) | Получает поле, позволяющее находить элементы с указанным полем End. |
| [getEndTimeZoneId()](#getEndTimeZoneId--) | Получает поле, позволяющее находить элементы с указанным EndTimeZoneId. |
| [getLocation()](#getLocation--) | Получает поле, позволяющее находить элементы с указанным Location. |
| [getOriginalStart()](#getOriginalStart--) | Получает поле, позволяющее находить элементы с указанным полем OriginalStart. |
| [getStart()](#getStart--) | Получает поле, позволяющее находить элементы с указанным полем Start. |
| [getStartTimeZoneId()](#getStartTimeZoneId--) | Получает поле, позволяющее находить элементы с указанным StartTimeZoneId. |
| [hashCode()](#hashCode--) |  |
| [isAllDayEvent()](#isAllDayEvent--) | Получает поле, позволяющее находить элементы AllDayEvent. |
| [isCancelled()](#isCancelled--) | Получает поле, позволяющее находить отменённые элементы. |
| [isMeeting()](#isMeeting--) | Получает поле, позволяющее находить элементы Meeting. |
| [isOrganizer()](#isOrganizer--) | Получает поле, позволяющее находить элементы, где пользователь является организатором. |
| [isRecurring()](#isRecurring--) | Получает поле, позволяющее находить повторяющиеся элементы. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendarView(Date startDate, Date endDate, int maxEntriesReturned)](#setCalendarView-java.util.Date-java.util.Date-int-) | Если указано CalendarView, сервис возвращает список отдельных календарных элементов и вхождений повторяющихся календарных элементов в диапазоне, указанном StartDate и EndDate. |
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
### getEnd() {#getEnd--}
```
public final DateComparisonField getEnd()
```


Получает поле, позволяющее находить элементы с указанным полем End.

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getEndTimeZoneId() {#getEndTimeZoneId--}
```
public final StringComparisonField getEndTimeZoneId()
```


Получает поле, позволяющее находить элементы с указанным EndTimeZoneId.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getLocation() {#getLocation--}
```
public final StringComparisonField getLocation()
```


Получает поле, позволяющее находить элементы с указанным Location.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getOriginalStart() {#getOriginalStart--}
```
public final DateComparisonField getOriginalStart()
```


Получает поле, позволяющее находить элементы с указанным полем OriginalStart.

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getStart() {#getStart--}
```
public final DateComparisonField getStart()
```


Получает поле, позволяющее находить элементы с указанным полем Start.

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getStartTimeZoneId() {#getStartTimeZoneId--}
```
public final StringComparisonField getStartTimeZoneId()
```


Получает поле, позволяющее находить элементы с указанным StartTimeZoneId.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isAllDayEvent() {#isAllDayEvent--}
```
public final BoolComparisonField isAllDayEvent()
```


Получает поле, позволяющее находить элементы AllDayEvent.

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isCancelled() {#isCancelled--}
```
public final BoolComparisonField isCancelled()
```


Получает поле, позволяющее находить отменённые элементы.

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isMeeting() {#isMeeting--}
```
public final BoolComparisonField isMeeting()
```


Получает поле, позволяющее находить элементы Meeting.

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isOrganizer() {#isOrganizer--}
```
public final BoolComparisonField isOrganizer()
```


Получает поле, позволяющее находить элементы, где пользователь является организатором.

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isRecurring() {#isRecurring--}
```
public final BoolComparisonField isRecurring()
```


Получает поле, позволяющее находить повторяющиеся элементы.

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setCalendarView(Date startDate, Date endDate, int maxEntriesReturned) {#setCalendarView-java.util.Date-java.util.Date-int-}
```
public final void setCalendarView(Date startDate, Date endDate, int maxEntriesReturned)
```


Если указано CalendarView, сервис возвращает список отдельных календарных элементов и вхождений повторяющихся календарных элементов в диапазоне, указанном StartDate и EndDate.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| startDate | java.util.Date | Определяет начало временного интервала, запрашиваемого для календарных элементов. |
| endDate | java.util.Date | Определяет конец временного интервала, запрашиваемого для календарных элементов. |
| maxEntriesReturned | int | Описывает максимальное количество результатов. (Значение <= 0 означает все результаты) |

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

