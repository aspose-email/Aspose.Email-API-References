---
title: "PageSettingsAsync"
second_title: "Aspose.Email for Java API Reference"
description: "Настройки асинхронного метода ImapClient.BeginListMessagesByPage."
type: docs
weight: 582
url: /ru/java/com.aspose.email/pagesettingsasync/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.PageSettings](../../com.aspose.email/pagesettings)
```
public class PageSettingsAsync extends PageSettings
```

Настройки асинхронного метода ImapClient.BeginListMessagesByPage.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PageSettingsAsync()](#PageSettingsAsync--) | Инициализирует новый экземпляр класса PageSettingsAsync. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscendingSorting()](#getAscendingSorting--) | Получает или задаёт значение, указывающее, использует ли клиент сортировку по возрастанию или убыванию. |
| [getCallback()](#getCallback--) | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| [getClass()](#getClass--) |  |
| [getConnection()](#getConnection--) | Подключение к серверу. |
| [getFolderName()](#getFolderName--) | Папка сообщений |
| [getIgnoreExceptions()](#getIgnoreExceptions--) | Если свойство установлено в true, исключения, возникающие во время обработки сообщения, будут перехвачены и помещены в ImapPageInfo.Items.Exceptions. |
| [getState()](#getState--) | Состояние. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscendingSorting(boolean value)](#setAscendingSorting-boolean-) | Получает или задаёт значение, указывающее, использует ли клиент сортировку по возрастанию или убыванию. |
| [setCallback(System.AsyncCallback value)](#setCallback-com.aspose.ms.System.AsyncCallback-) | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| [setConnection(IConnection value)](#setConnection-com.aspose.email.IConnection-) | Подключение к серверу. |
| [setFolderName(String value)](#setFolderName-java.lang.String-) | Папка сообщений |
| [setIgnoreExceptions(boolean value)](#setIgnoreExceptions-boolean-) | Если свойство установлено в true, исключения, возникающие во время обработки сообщения, будут перехвачены и помещены в ImapPageInfo.Items.Exceptions. |
| [setState(Object value)](#setState-java.lang.Object-) | Состояние. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PageSettingsAsync() {#PageSettingsAsync--}
```
public PageSettingsAsync()
```


Инициализирует новый экземпляр класса PageSettingsAsync.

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
### getAscendingSorting() {#getAscendingSorting--}
```
public final boolean getAscendingSorting()
```


Получает или задает значение, указывающее, использует ли клиент сортировку по возрастанию или убыванию. Установите true, если хотите использовать сортировку по возрастанию, иначе установите false.

**Returns:**
boolean
### getCallback() {#getCallback--}
```
public final System.AsyncCallback getCallback()
```


Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится.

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


Подключение к серверу.

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getFolderName() {#getFolderName--}
```
public final String getFolderName()
```


Папка сообщений

**Returns:**
java.lang.String
### getIgnoreExceptions() {#getIgnoreExceptions--}
```
public final boolean getIgnoreExceptions()
```


Если свойство установлено в true, исключения, возникающие во время обработки сообщения, будут перехвачены и помещены в ImapPageInfo.Items.Exceptions.

**Returns:**
boolean
### getState() {#getState--}
```
public final Object getState()
```


Состояние.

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


Получает или задает значение, указывающее, использует ли клиент сортировку по возрастанию или убыванию. Установите true, если хотите использовать сортировку по возрастанию, иначе установите false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setCallback(System.AsyncCallback value) {#setCallback-com.aspose.ms.System.AsyncCallback-}
```
public final void setCallback(System.AsyncCallback value)
```


Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.AsyncCallback |  |

### setConnection(IConnection value) {#setConnection-com.aspose.email.IConnection-}
```
public final void setConnection(IConnection value)
```


Подключение к серверу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [IConnection](../../com.aspose.email/iconnection) |  |

### setFolderName(String value) {#setFolderName-java.lang.String-}
```
public final void setFolderName(String value)
```


Папка сообщений

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setIgnoreExceptions(boolean value) {#setIgnoreExceptions-boolean-}
```
public final void setIgnoreExceptions(boolean value)
```


Если свойство установлено в true, исключения, возникающие во время обработки сообщения, будут перехвачены и помещены в ImapPageInfo.Items.Exceptions.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setState(Object value) {#setState-java.lang.Object-}
```
public final void setState(Object value)
```


Состояние.

**Parameters:**
| Параметр | Тип | Описание |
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

