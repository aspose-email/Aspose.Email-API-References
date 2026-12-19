---
title: "ImapRestoreSettingsAsync"
second_title: "Aspose.Email for Java API Reference"
description: "Настройки для асинхронного метода ImapClient.Restore."
type: docs
weight: 347
url: /ru/java/com.aspose.email/imaprestoresettingsasync/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ImapRestoreSettings](../../com.aspose.email/imaprestoresettings)
```
public class ImapRestoreSettingsAsync extends ImapRestoreSettings
```

Настройки для асинхронного метода ImapClient.Restore.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ImapRestoreSettingsAsync()](#ImapRestoreSettingsAsync--) | Инициализирует новый экземпляр класса RestoreSettingsAsync. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBeforeItemCallback()](#getBeforeItemCallback--) | Обратный вызов, вызываемый при обработке следующего элемента (сообщения или папки). |
| [getCallback()](#getCallback--) | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| [getClass()](#getClass--) |  |
| [getConnection()](#getConnection--) | Подключение к серверу. |
| [getFolders()](#getFolders--) | Папки, которые необходимо восстановить. |
| [getNumberOfAttemptsToRrepeat()](#getNumberOfAttemptsToRrepeat--) | Получает или задаёт значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз. |
| [getOptions()](#getOptions--) | Параметры восстановления. |
| [getRecursive()](#getRecursive--) | Указывает, что вложенные папки также должны быть восстановлены |
| [getRemoveNonexistentFolders()](#getRemoveNonexistentFolders--) | Указывает, что почтовые папки, которые не имеют соответствующих папок в личном хранилище, должны быть удалены |
| [getRemoveNonexistentItems()](#getRemoveNonexistentItems--) | Указывает, что почтовые элементы, которые не имеют соответствующих элементов в личном хранилище, должны быть удалены |
| [getRestoreConnection()](#getRestoreConnection--) | Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [getState()](#getState--) | Состояние. |
| [getTimeoutBetweenAttempts()](#getTimeoutBetweenAttempts--) | Получает или задаёт значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBeforeItemCallback(BeforeItemCallback value)](#setBeforeItemCallback-com.aspose.email.BeforeItemCallback-) | Обратный вызов, вызываемый при обработке следующего элемента (сообщения или папки). |
| [setCallback(System.AsyncCallback value)](#setCallback-com.aspose.ms.System.AsyncCallback-) | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| [setConnection(IConnection value)](#setConnection-com.aspose.email.IConnection-) | Подключение к серверу. |
| [setFolders(ImapFolderInfoCollection value)](#setFolders-com.aspose.email.ImapFolderInfoCollection-) | Папки, которые необходимо восстановить. |
| [setNumberOfAttemptsToRrepeat(int value)](#setNumberOfAttemptsToRrepeat-int-) | Получает или задаёт значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз. |
| [setOptions(int value)](#setOptions-int-) | Параметры восстановления. |
| [setRecursive(boolean value)](#setRecursive-boolean-) | Указывает, что вложенные папки также должны быть восстановлены |
| [setRemoveNonexistentFolders(boolean value)](#setRemoveNonexistentFolders-boolean-) | Указывает, что почтовые папки, которые не имеют соответствующих папок в личном хранилище, должны быть удалены |
| [setRemoveNonexistentItems(boolean value)](#setRemoveNonexistentItems-boolean-) | Указывает, что почтовые элементы, которые не имеют соответствующих элементов в личном хранилище, должны быть удалены |
| [setRestoreConnection(boolean value)](#setRestoreConnection-boolean-) | Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [setState(Object value)](#setState-java.lang.Object-) | Состояние. |
| [setTimeoutBetweenAttempts(int value)](#setTimeoutBetweenAttempts-int-) | Получает или задаёт значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [toString()](#toString--) |  |
| [to_RestoreSettings(int options)](#to-RestoreSettings-int-) | Преобразует перечислимые параметры в класс |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImapRestoreSettingsAsync() {#ImapRestoreSettingsAsync--}
```
public ImapRestoreSettingsAsync()
```


Инициализирует новый экземпляр класса RestoreSettingsAsync.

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
### getBeforeItemCallback() {#getBeforeItemCallback--}
```
public final BeforeItemCallback getBeforeItemCallback()
```


Обратный вызов, вызываемый при обработке следующего элемента (сообщения или папки).

**Returns:**
[BeforeItemCallback](../../com.aspose.email/beforeitemcallback)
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
### getFolders() {#getFolders--}
```
public final ImapFolderInfoCollection getFolders()
```


Папки, которые необходимо восстановить.

**Returns:**
[ImapFolderInfoCollection](../../com.aspose.email/imapfolderinfocollection)
### getNumberOfAttemptsToRrepeat() {#getNumberOfAttemptsToRrepeat--}
```
public final int getNumberOfAttemptsToRrepeat()
```


Получает или задает значение, которое определяет количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available, клиент пытается выполнить её снова.

**Returns:**
int
### getOptions() {#getOptions--}
```
public final int getOptions()
```


Параметры восстановления.

**Returns:**
int
### getRecursive() {#getRecursive--}
```
public final boolean getRecursive()
```


Указывает, что вложенные папки также должны быть восстановлены

**Returns:**
boolean
### getRemoveNonexistentFolders() {#getRemoveNonexistentFolders--}
```
public final boolean getRemoveNonexistentFolders()
```


Указывает, что почтовые папки, которые не имеют соответствующих папок в личном хранилище, должны быть удалены

**Returns:**
boolean
### getRemoveNonexistentItems() {#getRemoveNonexistentItems--}
```
public final boolean getRemoveNonexistentItems()
```


Указывает, что почтовые элементы, которые не имеют соответствующих элементов в личном хранилище, должны быть удалены

**Returns:**
boolean
### getRestoreConnection() {#getRestoreConnection--}
```
public final boolean getRestoreConnection()
```


Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat.

**Returns:**
boolean
### getState() {#getState--}
```
public final Object getState()
```


Состояние.

**Returns:**
java.lang.Object
### getTimeoutBetweenAttempts() {#getTimeoutBetweenAttempts--}
```
public final int getTimeoutBetweenAttempts()
```


Получает или задаёт значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat.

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




### setBeforeItemCallback(BeforeItemCallback value) {#setBeforeItemCallback-com.aspose.email.BeforeItemCallback-}
```
public final void setBeforeItemCallback(BeforeItemCallback value)
```


Обратный вызов, вызываемый при обработке следующего элемента (сообщения или папки).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [BeforeItemCallback](../../com.aspose.email/beforeitemcallback) |  |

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

### setFolders(ImapFolderInfoCollection value) {#setFolders-com.aspose.email.ImapFolderInfoCollection-}
```
public final void setFolders(ImapFolderInfoCollection value)
```


Папки, которые необходимо восстановить.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ImapFolderInfoCollection](../../com.aspose.email/imapfolderinfocollection) |  |

### setNumberOfAttemptsToRrepeat(int value) {#setNumberOfAttemptsToRrepeat-int-}
```
public final void setNumberOfAttemptsToRrepeat(int value)
```


Получает или задает значение, которое определяет количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available, клиент пытается выполнить её снова.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setOptions(int value) {#setOptions-int-}
```
public final void setOptions(int value)
```


Параметры восстановления.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setRecursive(boolean value) {#setRecursive-boolean-}
```
public final void setRecursive(boolean value)
```


Указывает, что вложенные папки также должны быть восстановлены

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setRemoveNonexistentFolders(boolean value) {#setRemoveNonexistentFolders-boolean-}
```
public final void setRemoveNonexistentFolders(boolean value)
```


Указывает, что почтовые папки, которые не имеют соответствующих папок в личном хранилище, должны быть удалены

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setRemoveNonexistentItems(boolean value) {#setRemoveNonexistentItems-boolean-}
```
public final void setRemoveNonexistentItems(boolean value)
```


Указывает, что почтовые элементы, которые не имеют соответствующих элементов в личном хранилище, должны быть удалены

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setRestoreConnection(boolean value) {#setRestoreConnection-boolean-}
```
public final void setRestoreConnection(boolean value)
```


Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat.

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

### setTimeoutBetweenAttempts(int value) {#setTimeoutBetweenAttempts-int-}
```
public final void setTimeoutBetweenAttempts(int value)
```


Получает или задаёт значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat.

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
### to_RestoreSettings(int options) {#to-RestoreSettings-int-}
```
public static ImapRestoreSettings to_RestoreSettings(int options)
```


Преобразует перечислимые параметры в класс

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | int | Параметры для преобразования |

**Returns:**
[ImapRestoreSettings](../../com.aspose.email/imaprestoresettings)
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

