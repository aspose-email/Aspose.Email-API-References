---
title: "ICommand"
second_title: "Aspose.Email for Java API 参考"
description: "定义一个命令。"
type: docs
weight: 318
url: /zh/java/com.aspose.email/icommand/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public abstract class ICommand implements System.IDisposable, Closeable
```

定义一个命令。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ICommand()](#ICommand--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [canExecute()](#canExecute--) | 定义用于确定命令在当前状态下是否可以执行的操作符。 |
| [close()](#close--) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [execute()](#execute--) | 定义在调用命令时要调用的方法。 |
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


定义用于确定命令在当前状态下是否可以执行的操作符。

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### execute() {#execute--}
```
public abstract ICommand execute()
```


定义在调用命令时要调用的方法。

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

