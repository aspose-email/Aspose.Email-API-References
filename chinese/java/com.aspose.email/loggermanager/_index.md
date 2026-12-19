---
title: "LoggerManager"
second_title: "Aspose.Email for Java API 参考"
description: "控制日志记录器创建的静态管理器。"
type: docs
weight: 376
url: /zh/java/com.aspose.email/loggermanager/
---

**Inheritance:**
java.lang.Object
```
public class LoggerManager
```

控制日志记录器创建的静态管理器。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [LoggerManager()](#LoggerManager--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [addLogger(String name, Logger logger)](#addLogger-java.lang.String-com.aspose.email.Logger-) | 向 LoggerManager 添加具有指定名称的记录器。 |
| [containsLogger(String name)](#containsLogger-java.lang.String-) | 确定日志记录器缓存是否包含具有指定日志记录器名称的对象。 |
| [createLogger(String name, Appender appender)](#createLogger-java.lang.String-com.aspose.email.Appender-) | 创建具有指定名称和附加器的日志记录器。 |
| [createLogger(String name, Appender[] appenders)](#createLogger-java.lang.String-com.aspose.email.Appender...-) | 创建具有指定名称和附加器的日志记录器。 |
| [createLogger(String name, LogLevel severity, Appender appender)](#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender-) | 创建具有指定名称和附加器的日志记录器。 |
| [createLogger(String name, LogLevel severity, Appender[] appenders)](#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender...-) | 创建具有指定名称和附加器的日志记录器。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getLogger(String name)](#getLogger-java.lang.String-) | 根据指定名称获取日志记录器。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeLogger(String name)](#removeLogger-java.lang.String-) | 移除具有指定名称的日志记录器。 |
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


向 LoggerManager 添加具有指定名称的记录器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |
| logger | [Logger](../../com.aspose.email/logger) | The logger. |

### containsLogger(String name) {#containsLogger-java.lang.String-}
```
public static boolean containsLogger(String name)
```


确定日志记录器缓存是否包含具有指定日志记录器名称的对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |

**Returns:**
boolean - 如果日志记录器缓存包含具有该键的元素，则为 true；否则为 false。
### createLogger(String name, Appender appender) {#createLogger-java.lang.String-com.aspose.email.Appender-}
```
public static Logger createLogger(String name, Appender appender)
```


创建具有指定名称和附加器的日志记录器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |
| appender | [Appender](../../com.aspose.email/appender) | The appender. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
### createLogger(String name, Appender[] appenders) {#createLogger-java.lang.String-com.aspose.email.Appender...-}
```
public static Logger createLogger(String name, Appender[] appenders)
```


创建具有指定名称和附加器的日志记录器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |
| appenders | [Appender\[\]](../../com.aspose.email/appender) | The appender. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
### createLogger(String name, LogLevel severity, Appender appender) {#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender-}
```
public static Logger createLogger(String name, LogLevel severity, Appender appender)
```


创建具有指定名称和附加器的日志记录器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |
| severity | [LogLevel](../../com.aspose.email/loglevel) | The severity. |
| appender | [Appender](../../com.aspose.email/appender) | The appender. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
### createLogger(String name, LogLevel severity, Appender[] appenders) {#createLogger-java.lang.String-com.aspose.email.LogLevel-com.aspose.email.Appender...-}
```
public static Logger createLogger(String name, LogLevel severity, Appender[] appenders)
```


创建具有指定名称和附加器的日志记录器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |
| severity | [LogLevel](../../com.aspose.email/loglevel) | The severity. |
| appenders | [Appender\[\]](../../com.aspose.email/appender) | The appenders array. |

**Returns:**
[Logger](../../com.aspose.email/logger) - The created logger.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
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


根据指定名称获取日志记录器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |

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


移除具有指定名称的日志记录器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 日志记录器名称。 |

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

