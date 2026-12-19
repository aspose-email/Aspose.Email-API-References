---
title: "ICommand"
second_title: "Aspose.Email for Java API Reference"
description: "Определяет команду."
type: docs
weight: 318
url: /ru/java/com.aspose.email/icommand/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public abstract class ICommand implements System.IDisposable, Closeable
```

Определяет команду.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ICommand()](#ICommand--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [canExecute()](#canExecute--) | Определяет оператор, который определяет, может ли команда выполняться в текущем состоянии. |
| [close()](#close--) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [execute()](#execute--) | Определяет метод, который будет вызван при выполнении команды. |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ICommand() {#ICommand--}
```
public ICommand()
```


### canExecute() {#canExecute--}
```
public abstract boolean canExecute()
```


Определяет оператор, который определяет, может ли команда выполняться в текущем состоянии.

**Returns:**
boolean
### close() {#close--}
```
public void close()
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
### execute() {#execute--}
```
public abstract ICommand execute()
```


Определяет метод, который будет вызван при выполнении команды.

**Returns:**
[ICommand](../../com.aspose.email/icommand) - Returns next command to execute. By default returns itself.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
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

