---
title: "MboxrdStorageWriter"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет writer хранилища формата mboxrd, который используется Thunderbird и другими почтовыми клиентами."
type: docs
weight: 510
url: /ru/java/com.aspose.email/mboxrdstoragewriter/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MboxStorageWriter](../../com.aspose.email/mboxstoragewriter)
```
public final class MboxrdStorageWriter extends MboxStorageWriter
```

Представляет записывающий хранилище формата mboxrd, этот формат используется в Thunderbird и других почтовых клиентах.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MboxrdStorageWriter(OutputStream stream, boolean leaveOpen)](#MboxrdStorageWriter-java.io.OutputStream-boolean-) | Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter). |
| [MboxrdStorageWriter(System.IO.Stream stream, boolean leaveOpen)](#MboxrdStorageWriter-com.aspose.ms.System.IO.Stream-boolean-) | Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter). |
| [MboxrdStorageWriter(String fileName, boolean leaveOpen)](#MboxrdStorageWriter-java.lang.String-boolean-) | Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter). |
| [MboxrdStorageWriter(OutputStream stream, MboxSaveOptions options)](#MboxrdStorageWriter-java.io.OutputStream-com.aspose.email.MboxSaveOptions-) | Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter). |
| [MboxrdStorageWriter(System.IO.Stream stream, MboxSaveOptions options)](#MboxrdStorageWriter-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxSaveOptions-) | Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter). |
| [MboxrdStorageWriter(String fileName, MboxSaveOptions options)](#MboxrdStorageWriter-java.lang.String-com.aspose.email.MboxSaveOptions-) | Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter). |
| [MboxrdStorageWriter(String fileName)](#MboxrdStorageWriter-java.lang.String-) | Конструктор для MboxrdStorageWriter. |
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [flush()](#flush--) | Сбросить. |
| [getBaseStream()](#getBaseStream--) | Получает базовый поток. |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
| [writeMessage(MailMessage message)](#writeMessage-com.aspose.email.MailMessage-) | Записывает сообщение во вложенный поток хранилища. |
| [writeMessage(MailMessage message, String[] fromMarker)](#writeMessage-com.aspose.email.MailMessage-java.lang.String---) | Записывает сообщение во вложенный поток хранилища. |
### MboxrdStorageWriter(OutputStream stream, boolean leaveOpen) {#MboxrdStorageWriter-java.io.OutputStream-boolean-}
```
public MboxrdStorageWriter(OutputStream stream, boolean leaveOpen)
```


Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток. |
| leaveOpen | boolean | если установить значение true, базовый поток останется открытым после освобождения. |

### MboxrdStorageWriter(System.IO.Stream stream, boolean leaveOpen) {#MboxrdStorageWriter-com.aspose.ms.System.IO.Stream-boolean-}
```
public MboxrdStorageWriter(System.IO.Stream stream, boolean leaveOpen)
```


Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Поток. |
| leaveOpen | boolean | если установить значение true, базовый поток останется открытым после освобождения. |

### MboxrdStorageWriter(String fileName, boolean leaveOpen) {#MboxrdStorageWriter-java.lang.String-boolean-}
```
public MboxrdStorageWriter(String fileName, boolean leaveOpen)
```


Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |
| leaveOpen | boolean | если установить значение true, базовый поток останется открытым после освобождения. |

### MboxrdStorageWriter(OutputStream stream, MboxSaveOptions options) {#MboxrdStorageWriter-java.io.OutputStream-com.aspose.email.MboxSaveOptions-}
```
public MboxrdStorageWriter(OutputStream stream, MboxSaveOptions options)
```


Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток. |
| options | [MboxSaveOptions](../../com.aspose.email/mboxsaveoptions) | Дополнительные параметры [MboxSaveOptions](../../com.aspose.email/mboxsaveoptions) |

### MboxrdStorageWriter(System.IO.Stream stream, MboxSaveOptions options) {#MboxrdStorageWriter-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxSaveOptions-}
```
public MboxrdStorageWriter(System.IO.Stream stream, MboxSaveOptions options)
```


Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Поток. |
| options | [MboxSaveOptions](../../com.aspose.email/mboxsaveoptions) | Дополнительные параметры [MboxSaveOptions](../../com.aspose.email/mboxsaveoptions) |

### MboxrdStorageWriter(String fileName, MboxSaveOptions options) {#MboxrdStorageWriter-java.lang.String-com.aspose.email.MboxSaveOptions-}
```
public MboxrdStorageWriter(String fileName, MboxSaveOptions options)
```


Инициализирует новый экземпляр класса [MboxrdStorageWriter](../../com.aspose.email/mboxrdstoragewriter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |
| options | [MboxSaveOptions](../../com.aspose.email/mboxsaveoptions) | Дополнительные параметры [MboxSaveOptions](../../com.aspose.email/mboxsaveoptions) |

### MboxrdStorageWriter(String fileName) {#MboxrdStorageWriter-java.lang.String-}
```
public MboxrdStorageWriter(String fileName)
```


Конструктор для MboxrdStorageWriter.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | объект java.lang.String. |

### close() {#close--}
```
public void close()
```




### dispose() {#dispose--}
```
public final void dispose()
```


Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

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
### flush() {#flush--}
```
public void flush()
```


Сбросить.

### getBaseStream() {#getBaseStream--}
```
public InputStream getBaseStream()
```


Получает базовый поток.

Значение: базовый поток.

**Returns:**
java.io.InputStream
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

### writeMessage(MailMessage message) {#writeMessage-com.aspose.email.MailMessage-}
```
public String writeMessage(MailMessage message)
```


Записывает сообщение во вложенный поток хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение, в которое записывается. |

**Returns:**
java.lang.String — строковый идентификатор добавленного сообщения.
### writeMessage(MailMessage message, String[] fromMarker) {#writeMessage-com.aspose.email.MailMessage-java.lang.String---}
```
public String writeMessage(MailMessage message, String[] fromMarker)
```


Записывает сообщение во вложенный поток хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение, в которое записывается. |
| fromMarker | java.lang.String[] | Получает маркер From при записи файла хранилища MBox. |

**Returns:**
java.lang.String — строковый идентификатор добавленного сообщения.
