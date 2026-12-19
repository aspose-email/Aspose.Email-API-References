---
title: "CalendarReader"
second_title: "Aspose.Email for Java API Reference"
description: "Позволяет читать календарь с множеством событий в объект Appointment из файла или потока."
type: docs
weight: 97
url: /ru/java/com.aspose.email/calendarreader/
---

**Inheritance:**
java.lang.Object
```
public class CalendarReader
```

Позволяет читать календарь с множеством событий в объект Appointment из файла или потока.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [CalendarReader(String path)](#CalendarReader-java.lang.String-) | Инициализирует новый экземпляр CalendarReader с исходным файлом и параметрами загрузки Appointment по умолчанию. |
| [CalendarReader(String path, AppointmentLoadOptions options)](#CalendarReader-java.lang.String-com.aspose.email.AppointmentLoadOptions-) | Инициализирует новый экземпляр CalendarReader с исходным файлом и параметрами загрузки Appointment. |
| [CalendarReader(InputStream stream)](#CalendarReader-java.io.InputStream-) | Инициализирует новый экземпляр CalendarReader с исходным потоком и параметрами загрузки Appointment по умолчанию. |
| [CalendarReader(InputStream stream, AppointmentLoadOptions options)](#CalendarReader-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-) | Инициализирует новый экземпляр CalendarReader с исходным потоком и параметрами загрузки Appointment. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Получает количество компонентов Vevent. |
| [getCurrent()](#getCurrent--) | Текущее читаемое событие. |
| [getMethod()](#getMethod--) | Получает тип метода объекта iCalendar, связанный с объектом календаря. |
| [getVersion()](#getVersion--) | Получает версию календаря. |
| [hashCode()](#hashCode--) |  |
| [isMultiEvents()](#isMultiEvents--) | Определяет, содержит ли календарь несколько событий. |
| [loadAsMultiple()](#loadAsMultiple--) | Загружает список событий из календаря с несколькими событиями. |
| [nextEvent()](#nextEvent--) | Считывает следующее событие из источника и сохраняет его в Current. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CalendarReader(String path) {#CalendarReader-java.lang.String-}
```
public CalendarReader(String path)
```


Инициализирует новый экземпляр CalendarReader с исходным файлом и параметрами загрузки Appointment по умолчанию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | java.lang.String | Путь к исходному файлу. |

### CalendarReader(String path, AppointmentLoadOptions options) {#CalendarReader-java.lang.String-com.aspose.email.AppointmentLoadOptions-}
```
public CalendarReader(String path, AppointmentLoadOptions options)
```


Инициализирует новый экземпляр CalendarReader с исходным файлом и параметрами загрузки Appointment.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | java.lang.String | Путь к исходному файлу. |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | Дополнительные параметры загрузки. |

### CalendarReader(InputStream stream) {#CalendarReader-java.io.InputStream-}
```
public CalendarReader(InputStream stream)
```


Инициализирует новый экземпляр CalendarReader с исходным потоком и параметрами загрузки Appointment по умолчанию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Исходный поток. |

### CalendarReader(InputStream stream, AppointmentLoadOptions options) {#CalendarReader-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-}
```
public CalendarReader(InputStream stream, AppointmentLoadOptions options)
```


Инициализирует новый экземпляр CalendarReader с исходным потоком и параметрами загрузки Appointment.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Исходный поток. |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | Дополнительные параметры загрузки. |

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


Получает количество компонентов Vevent.

**Returns:**
int
### getCurrent() {#getCurrent--}
```
public final Appointment getCurrent()
```


Текущее читаемое событие.

**Returns:**
[Appointment](../../com.aspose.email/appointment)
### getMethod() {#getMethod--}
```
public final int getMethod()
```


Получает тип метода объекта iCalendar, связанный с объектом календаря.

**Returns:**
int
### getVersion() {#getVersion--}
```
public final String getVersion()
```


Получает версию календаря.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isMultiEvents() {#isMultiEvents--}
```
public final boolean isMultiEvents()
```


Определяет, содержит ли календарь несколько событий.

**Returns:**
boolean
### loadAsMultiple() {#loadAsMultiple--}
```
public final List<Appointment> loadAsMultiple()
```


Загружает список событий из календаря с несколькими событиями.

**Returns:**
java.util.List<com.aspose.email.Appointment> -
### nextEvent() {#nextEvent--}
```
public final boolean nextEvent()
```


Считывает следующее событие из источника и сохраняет его в Current.

**Returns:**
boolean - True если успешно, иначе false.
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

