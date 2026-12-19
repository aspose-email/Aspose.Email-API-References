---
title: "BackupSettings"
second_title: "Aspose.Email for Java API Reference"
description: "Класс содержит параметры для операции резервного копирования"
type: docs
weight: 78
url: /ru/java/com.aspose.email/backupsettings/
---

**Inheritance:**
java.lang.Object
```
public class BackupSettings
```

Класс содержит параметры для операции резервного копирования
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [BackupSettings()](#BackupSettings--) | Создаёт новый экземпляр класса [BackupSettings](../../com.aspose.email/backupsettings) |
| [BackupSettings(int options)](#BackupSettings-int-) | Создаёт новый экземпляр класса [BackupSettings](../../com.aspose.email/backupsettings) |
| [BackupSettings(boolean executeRecursively, boolean restoreConnection, int numberOfAttempts, int timeoutBetweenAttempts)](#BackupSettings-boolean-boolean-int-int-) | Создаёт новый экземпляр класса [BackupSettings](../../com.aspose.email/backupsettings) |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefault()](#getDefault--) | Получает класс [BackupSettings](../../com.aspose.email/backupsettings) с настройками по умолчанию |
| [getExecuteRecursively()](#getExecuteRecursively--) | Получает или задаёт значение, определяющее, следует ли выполнять резервное копирование рекурсивно |
| [getNumberOfAttemptsToRrepeat()](#getNumberOfAttemptsToRrepeat--) | Получает или задаёт значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз. |
| [getRestoreConnection()](#getRestoreConnection--) | Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [getTimeoutBetweenAttempts()](#getTimeoutBetweenAttempts--) | Получает или задаёт значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setExecuteRecursively(boolean value)](#setExecuteRecursively-boolean-) | Получает или задаёт значение, определяющее, следует ли выполнять резервное копирование рекурсивно |
| [setNumberOfAttemptsToRrepeat(int value)](#setNumberOfAttemptsToRrepeat-int-) | Получает или задаёт значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз. |
| [setRestoreConnection(boolean value)](#setRestoreConnection-boolean-) | Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [setTimeoutBetweenAttempts(int value)](#setTimeoutBetweenAttempts-int-) | Получает или задаёт значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [toString()](#toString--) |  |
| [to_BackupSettings(int options)](#to-BackupSettings-int-) | Преобразует перечислимые параметры в класс |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### BackupSettings() {#BackupSettings--}
```
public BackupSettings()
```


Создаёт новый экземпляр класса [BackupSettings](../../com.aspose.email/backupsettings)

### BackupSettings(int options) {#BackupSettings-int-}
```
public BackupSettings(int options)
```


Создаёт новый экземпляр класса [BackupSettings](../../com.aspose.email/backupsettings)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | int | перечисляет параметры резервного копирования |

### BackupSettings(boolean executeRecursively, boolean restoreConnection, int numberOfAttempts, int timeoutBetweenAttempts) {#BackupSettings-boolean-boolean-int-int-}
```
public BackupSettings(boolean executeRecursively, boolean restoreConnection, int numberOfAttempts, int timeoutBetweenAttempts)
```


Создаёт новый экземпляр класса [BackupSettings](../../com.aspose.email/backupsettings)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| executeRecursively | boolean | определяет, следует ли выполнять резервное копирование рекурсивно |
| restoreConnection | boolean | определяет, необходимо ли восстанавливать соединение в случае принудительного закрытия соединения сервером |
| numberOfAttempts | int | определяет количество попыток повторить неудавшуюся операцию |
| timeoutBetweenAttempts | int | определяет тайм-аут (в миллисекундах) между попытками повторного выполнения операции |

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
### getDefault() {#getDefault--}
```
public static BackupSettings getDefault()
```


Получает класс [BackupSettings](../../com.aspose.email/backupsettings) с настройками по умолчанию

**Returns:**
[BackupSettings](../../com.aspose.email/backupsettings)
### getExecuteRecursively() {#getExecuteRecursively--}
```
public final boolean getExecuteRecursively()
```


Получает или задаёт значение, определяющее, следует ли выполнять резервное копирование рекурсивно

**Returns:**
boolean
### getNumberOfAttemptsToRrepeat() {#getNumberOfAttemptsToRrepeat--}
```
public final int getNumberOfAttemptsToRrepeat()
```


Получает или задает значение, которое определяет количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available, клиент пытается выполнить её снова.

**Returns:**
int
### getRestoreConnection() {#getRestoreConnection--}
```
public final boolean getRestoreConnection()
```


Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat.

**Returns:**
boolean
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




### setExecuteRecursively(boolean value) {#setExecuteRecursively-boolean-}
```
public final void setExecuteRecursively(boolean value)
```


Получает или задаёт значение, определяющее, следует ли выполнять резервное копирование рекурсивно

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setNumberOfAttemptsToRrepeat(int value) {#setNumberOfAttemptsToRrepeat-int-}
```
public final void setNumberOfAttemptsToRrepeat(int value)
```


Получает или задает значение, которое определяет количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP пытается повторить эту операцию согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available, клиент пытается выполнить её снова.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setRestoreConnection(boolean value) {#setRestoreConnection-boolean-}
```
public final void setRestoreConnection(boolean value)
```


Получает или задаёт значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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
### to_BackupSettings(int options) {#to-BackupSettings-int-}
```
public static BackupSettings to_BackupSettings(int options)
```


Преобразует перечислимые параметры в класс

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | int | Параметры для преобразования |

**Returns:**
[BackupSettings](../../com.aspose.email/backupsettings)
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

