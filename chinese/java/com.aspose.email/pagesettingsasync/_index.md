---
title: "PageSettingsAsync"
second_title: "Aspose.Email for Java API 参考"
description: "ImapClient.BeginListMessagesByPage 异步方法的设置。"
type: docs
weight: 582
url: /zh/java/com.aspose.email/pagesettingsasync/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.PageSettings](../../com.aspose.email/pagesettings)
```
public class PageSettingsAsync extends PageSettings
```

ImapClient.BeginListMessagesByPage 异步方法的设置。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PageSettingsAsync()](#PageSettingsAsync--) | 初始化 PageSettingsAsync 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscendingSorting()](#getAscendingSorting--) | 获取或设置指示客户端使用升序或降序排序的值。 |
| [getCallback()](#getCallback--) | 引用在相应的异步操作完成时要调用的方法。 |
| [getClass()](#getClass--) |  |
| [getConnection()](#getConnection--) | 到服务器的连接。 |
| [getFolderName()](#getFolderName--) | 消息文件夹 |
| [getIgnoreExceptions()](#getIgnoreExceptions--) | 如果属性设置为 true，则在消息处理期间发生的异常将被捕获并放入 ImapPageInfo.Items.Exceptions。 |
| [getState()](#getState--) | 状态。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscendingSorting(boolean value)](#setAscendingSorting-boolean-) | 获取或设置指示客户端使用升序或降序排序的值。 |
| [setCallback(System.AsyncCallback value)](#setCallback-com.aspose.ms.System.AsyncCallback-) | 引用在相应的异步操作完成时要调用的方法。 |
| [setConnection(IConnection value)](#setConnection-com.aspose.email.IConnection-) | 到服务器的连接。 |
| [setFolderName(String value)](#setFolderName-java.lang.String-) | 消息文件夹 |
| [setIgnoreExceptions(boolean value)](#setIgnoreExceptions-boolean-) | 如果属性设置为 true，则在消息处理期间发生的异常将被捕获并放入 ImapPageInfo.Items.Exceptions。 |
| [setState(Object value)](#setState-java.lang.Object-) | 状态。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PageSettingsAsync() {#PageSettingsAsync--}
```
public PageSettingsAsync()
```


初始化 PageSettingsAsync 类的新实例。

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
### getAscendingSorting() {#getAscendingSorting--}
```
public final boolean getAscendingSorting()
```


获取或设置指示客户端使用升序还是降序排序的值。如果想使用升序排序，请设为 true，否则设为 false。

**Returns:**
boolean
### getCallback() {#getCallback--}
```
public final System.AsyncCallback getCallback()
```


引用在相应的异步操作完成时要调用的方法。

**Returns:**
com.aspose.ms.System.AsyncCallback
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnection() {#getConnection--}
```
public final IConnection getConnection()
```


到服务器的连接。

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getFolderName() {#getFolderName--}
```
public final String getFolderName()
```


消息文件夹

**Returns:**
java.lang.String
### getIgnoreExceptions() {#getIgnoreExceptions--}
```
public final boolean getIgnoreExceptions()
```


如果属性设置为 true，则在消息处理期间发生的异常将被捕获并放入 ImapPageInfo.Items.Exceptions。

**Returns:**
boolean
### getState() {#getState--}
```
public final Object getState()
```


状态。

**Returns:**
java.lang.Object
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




### setAscendingSorting(boolean value) {#setAscendingSorting-boolean-}
```
public final void setAscendingSorting(boolean value)
```


获取或设置指示客户端使用升序还是降序排序的值。如果想使用升序排序，请设为 true，否则设为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setCallback(System.AsyncCallback value) {#setCallback-com.aspose.ms.System.AsyncCallback-}
```
public final void setCallback(System.AsyncCallback value)
```


引用在相应的异步操作完成时要调用的方法。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.AsyncCallback |  |

### setConnection(IConnection value) {#setConnection-com.aspose.email.IConnection-}
```
public final void setConnection(IConnection value)
```


到服务器的连接。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [IConnection](../../com.aspose.email/iconnection) |  |

### setFolderName(String value) {#setFolderName-java.lang.String-}
```
public final void setFolderName(String value)
```


消息文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setIgnoreExceptions(boolean value) {#setIgnoreExceptions-boolean-}
```
public final void setIgnoreExceptions(boolean value)
```


如果属性设置为 true，则在消息处理期间发生的异常将被捕获并放入 ImapPageInfo.Items.Exceptions。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setState(Object value) {#setState-java.lang.Object-}
```
public final void setState(Object value)
```


状态。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.Object |  |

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

