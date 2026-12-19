---
title: "LoggerManager"
second_title: "Aspose.Email for Java API Reference"
description: "Статический менеджер, контролирующий создание логгеров."
type: docs
weight: 376
url: /ru/java/com.aspose.email/loggermanager/
---

**Inheritance:**
java.lang.Object
```
public class LoggerManager
```

Статический менеджер, контролирующий создание логгеров.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [LoggerManager()](#LoggerManager--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [addLogger(String name, Logger logger)](#addLogger-java.lang.String-com.aspose.email.Logger-) | Добавляет логгер в LoggerManager с указанным именем. |
| [containsLogger(String name)](#containsLogger-java.lang.String-) | Определяет, содержит ли кэш логгеров объект с указанным именем логгера. |
| [createLogger(String name, Appender appender)](#createLogger-java.lang.String-com.aspose.email.Appender-) | Создаёт логгер с указанным именем и аппендером. |
| [createLogger(String name, Appender[] appenders)](#createLogger-java.lang.String-com.aspose.email.Appender...-) | Создаёт логгер с указанным именем и аппендером. |
| [createLogger(String name, LogLevel severity, Appender appender)](#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender-) | Создаёт логгер с указанным именем и аппендером. |
| [createLogger(String name, LogLevel severity, Appender[] appenders)](#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender...-) | Создаёт логгер с указанным именем и аппендером. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getLogger(String name)](#getLogger-java.lang.String-) | Получает логгер по указанному имени. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeLogger(String name)](#removeLogger-java.lang.String-) | Удаляет логгер с указанным именем. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoggerManager() {#LoggerManager--}
```
public LoggerManager()
```


### addLogger(String name, Logger logger) {#addLogger-java.lang.String-com.aspose.email.Logger-}
```
public static void addLogger(String name, Logger logger)
```


Добавляет логгер в LoggerManager с указанным именем.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |
| logger | [Logger](../../com.aspose.email/logger) | Логгер. |

### containsLogger(String name) {#containsLogger-java.lang.String-}
```
public static boolean containsLogger(String name)
```


Определяет, содержит ли кэш логгеров объект с указанным именем логгера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |

**Returns:**
boolean - true, если кэш логгеров содержит элемент с указанным ключом; иначе false.
### createLogger(String name, Appender appender) {#createLogger-java.lang.String-com.aspose.email.Appender-}
```
public static Logger createLogger(String name, Appender appender)
```


Создаёт логгер с указанным именем и аппендером.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |
| appender | [Appender](../../com.aspose.email/appender) | Аппендер. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
### createLogger(String name, Appender[] appenders) {#createLogger-java.lang.String-com.aspose.email.Appender...-}
```
public static Logger createLogger(String name, Appender[] appenders)
```


Создаёт логгер с указанным именем и аппендером.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |
| appenders | [Appender\[\]](../../com.aspose.email/appender) | Аппендер. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
### createLogger(String name, LogLevel severity, Appender appender) {#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender-}
```
public static Logger createLogger(String name, LogLevel severity, Appender appender)
```


Создаёт логгер с указанным именем и аппендером.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |
| severity | [LogLevel](../../com.aspose.email/loglevel) | Уровень важности. |
| appender | [Appender](../../com.aspose.email/appender) | Аппендер. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
### createLogger(String name, LogLevel severity, Appender[] appenders) {#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender...-}
```
public static Logger createLogger(String name, LogLevel severity, Appender[] appenders)
```


Создаёт логгер с указанным именем и аппендером.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |
| severity | [LogLevel](../../com.aspose.email/loglevel) | Уровень важности. |
| appenders | [Appender\[\]](../../com.aspose.email/appender) | Массив аппендеров. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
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
### getLogger(String name) {#getLogger-java.lang.String-}
```
public static Logger getLogger(String name)
```


Получает логгер по указанному имени.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The logger.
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




### removeLogger(String name) {#removeLogger-java.lang.String-}
```
public static void removeLogger(String name)
```


Удаляет логгер с указанным именем.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя логгера. |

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

