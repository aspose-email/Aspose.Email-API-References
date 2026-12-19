---
title: "MboxrdStorageReader"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет читатель хранилища формата mboxrd; этот формат используется Thunderbird и другими почтовыми клиентами."
type: docs
weight: 509
url: /ru/java/com.aspose.email/mboxrdstoragereader/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MboxStorageReader](../../com.aspose.email/mboxstoragereader)
```
public final class MboxrdStorageReader extends MboxStorageReader
```

Представляет читатель хранилища формата mboxrd, этот формат используется в Thunderbird и других почтовых клиентах.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MboxrdStorageReader(InputStream stream, MboxLoadOptions options)](#MboxrdStorageReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-) | Инициализирует новый экземпляр класса [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader). |
| [MboxrdStorageReader(System.IO.Stream stream, MboxLoadOptions options)](#MboxrdStorageReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-) | Инициализирует новый экземпляр класса [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader). |
| [MboxrdStorageReader(String fileName, MboxLoadOptions options)](#MboxrdStorageReader-java.lang.String-com.aspose.email.MboxLoadOptions-) | Инициализирует новый экземпляр класса [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader). |
## Методы

| Метод | Описание |
| --- | --- |
| [cancel()](#cancel--) | Этот метод используется для прерывания операции разделения, если splitInto выполняется асинхронно. |
| [close()](#close--) |  |
| [createReader(System.IO.Stream stream, MboxLoadOptions options)](#createReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-) | Создаёт экземпляр считывателя. |
| [createReader(InputStream stream, MboxLoadOptions options)](#createReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-) | Создаёт экземпляр считывателя. |
| [createReader(String fileName, MboxLoadOptions options)](#createReader-java.lang.String-com.aspose.email.MboxLoadOptions-) | Создаёт экземпляр считывателя. |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [enumerateMessageInfo()](#enumerateMessageInfo--) | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [enumerateMessageInfo(MailQuery query)](#enumerateMessageInfo-com.aspose.email.MailQuery-) | Перечисляет информацию о сообщениях, соответствующую указанному запросу. |
| [enumerateMessageInfo(int startIndex, int count)](#enumerateMessageInfo-int-int-) | Перечисляет указанное количество записей информации о сообщениях, начиная с заданного индекса. |
| [enumerateMessages()](#enumerateMessages--) | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [enumerateMessages(EmlLoadOptions options)](#enumerateMessages-com.aspose.email.EmlLoadOptions-) | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [enumerateMessages(EmlLoadOptions options, MailQuery query)](#enumerateMessages-com.aspose.email.EmlLoadOptions-com.aspose.email.MailQuery-) | Перечисляет почтовые сообщения, соответствующие указанному запросу, используя предоставленные параметры загрузки. |
| [enumerateMessages(EmlLoadOptions options, int startIndex, int count)](#enumerateMessages-com.aspose.email.EmlLoadOptions-int-int-) | Перечисляет указанное количество почтовых сообщений, начиная с заданного индекса, используя предоставленные параметры загрузки. |
| [enumerateMessages(MailQuery query)](#enumerateMessages-com.aspose.email.MailQuery-) | Перечисляет почтовые сообщения, соответствующие указанному запросу. |
| [enumerateMessages(int startIndex, int count)](#enumerateMessages-int-int-) | Перечисляет указанное количество почтовых сообщений, начиная с заданного индекса. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [extractMessage(String id, EmlLoadOptions options)](#extractMessage-java.lang.String-com.aspose.email.EmlLoadOptions-) | Получить сообщение из MBOX. |
| [getClass()](#getClass--) |  |
| [getCurrentDataSize()](#getCurrentDataSize--) | Получает количество байтов, считываемых методом ReadNextMessage. |
| [getEmlCopiedEventHandler()](#getEmlCopiedEventHandler--) | Событие, происходящее после успешного копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String). |
| [getEmlCopyingEventHandler()](#getEmlCopyingEventHandler--) | Событие, происходящее перед процессом копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String). |
| [getMboxFileCreatedEventHandler()](#getMboxFileCreatedEventHandler--) | Событие, происходящее при создании нового файла MBOX во время выполнения метода \#splitInto(long,String).splitInto(long,String). |
| [getMboxFileFilledEventHandler()](#getMboxFileFilledEventHandler--) | Событие, происходящее после заполнения файла MBOX данными в методе \#splitInto(long,String).splitInto(long,String). |
| [getTotalItemsCount()](#getTotalItemsCount--) | Возвращает количество сообщений в хранилище. |
| [hashCode()](#hashCode--) |  |
| [nextMessage()](#nextMessage--) | Получает информацию о следующем сообщении. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [readNextMessage()](#readNextMessage--) | Считывает следующее сообщение из базового потока хранилища. |
| [readNextMessage(EmlLoadOptions options)](#readNextMessage-com.aspose.email.EmlLoadOptions-) | Считывает следующее сообщение из базового потока хранилища. |
| [readNextMessage(String[] fromMarker)](#readNextMessage-java.lang.String---) | Считывает следующее сообщение из базового потока хранилища. |
| [readNextMessage(String[] fromMarker, EmlLoadOptions options)](#readNextMessage-java.lang.String---com.aspose.email.EmlLoadOptions-) | Считывает следующее сообщение из базового потока хранилища. |
| [setEmlCopiedEventHandler(MimeItemCopyEventHandler value)](#setEmlCopiedEventHandler-com.aspose.email.MimeItemCopyEventHandler-) | Событие, происходящее после успешного копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String). |
| [setEmlCopyingEventHandler(MimeItemCopyEventHandler value)](#setEmlCopyingEventHandler-com.aspose.email.MimeItemCopyEventHandler-) | Событие, происходящее перед процессом копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String). |
| [setMboxFileCreatedEventHandler(NewStorageEventHandler value)](#setMboxFileCreatedEventHandler-com.aspose.email.NewStorageEventHandler-) | Событие, происходящее при создании нового файла MBOX во время выполнения метода \#splitInto(long,String).splitInto(long,String). |
| [setMboxFileFilledEventHandler(NewStorageEventHandler value)](#setMboxFileFilledEventHandler-com.aspose.email.NewStorageEventHandler-) | Событие, происходящее после заполнения файла MBOX данными в методе \#splitInto(long,String).splitInto(long,String). |
| [splitInto(long chunkSize, String outputPath)](#splitInto-long-java.lang.String-) | Разделяет хранилище mbox на части меньшего размера. |
| [splitInto(long chunkSize, String outputPath, String partFileNamePrefix)](#splitInto-long-java.lang.String-java.lang.String-) | Разделяет хранилище mbox на части меньшего размера. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MboxrdStorageReader(InputStream stream, MboxLoadOptions options) {#MboxrdStorageReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-}
```
public MboxrdStorageReader(InputStream stream, MboxLoadOptions options)
```


Инициализирует новый экземпляр класса [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток. |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | Дополнительные параметры при загрузке хранилища Mbox[MboxLoadOptions](../../com.aspose.email/mboxloadoptions). |

### MboxrdStorageReader(System.IO.Stream stream, MboxLoadOptions options) {#MboxrdStorageReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-}
```
public MboxrdStorageReader(System.IO.Stream stream, MboxLoadOptions options)
```


Инициализирует новый экземпляр класса [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Поток. |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | Дополнительные параметры при загрузке хранилища Mbox[MboxLoadOptions](../../com.aspose.email/mboxloadoptions). |

### MboxrdStorageReader(String fileName, MboxLoadOptions options) {#MboxrdStorageReader-java.lang.String-com.aspose.email.MboxLoadOptions-}
```
public MboxrdStorageReader(String fileName, MboxLoadOptions options)
```


Инициализирует новый экземпляр класса [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | Дополнительные параметры при загрузке хранилища Mbox[MboxLoadOptions](../../com.aspose.email/mboxloadoptions). |

### cancel() {#cancel--}
```
public final void cancel()
```


Этот метод используется для прерывания операции разделения, если splitInto выполняется асинхронно.

### close() {#close--}
```
public void close()
```




### createReader(System.IO.Stream stream, MboxLoadOptions options) {#createReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-}
```
public static MboxStorageReader createReader(System.IO.Stream stream, MboxLoadOptions options)
```


Создаёт экземпляр считывателя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Поток. |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | Дополнительные параметры при загрузке хранилища Mbox[MboxLoadOptions](../../com.aspose.email/mboxloadoptions). |

**Returns:**
[MboxStorageReader](../../com.aspose.email/mboxstoragereader) - 
### createReader(InputStream stream, MboxLoadOptions options) {#createReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-}
```
public static MboxStorageReader createReader(InputStream stream, MboxLoadOptions options)
```


Создаёт экземпляр считывателя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток. |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | Дополнительные параметры при загрузке хранилища Mbox[MboxLoadOptions](../../com.aspose.email/mboxloadoptions). |

**Returns:**
[MboxStorageReader](../../com.aspose.email/mboxstoragereader) - 
### createReader(String fileName, MboxLoadOptions options) {#createReader-java.lang.String-com.aspose.email.MboxLoadOptions-}
```
public static MboxStorageReader createReader(String fileName, MboxLoadOptions options)
```


Создаёт экземпляр считывателя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String |  |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | Дополнительные параметры при загрузке хранилища Mbox[MboxLoadOptions](../../com.aspose.email/mboxloadoptions). |

**Returns:**
[MboxStorageReader](../../com.aspose.email/mboxstoragereader) - 
### dispose() {#dispose--}
```
public final void dispose()
```


Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

### enumerateMessageInfo() {#enumerateMessageInfo--}
```
public final System.Collections.Generic.IGenericEnumerable<MboxMessageInfo> enumerateMessageInfo()
```


Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MboxMessageInfo> -  System.Collections.Generic.IEnumerableltTgt , представляющий перечислитель, который перебирает сообщения в хранилище.
### enumerateMessageInfo(MailQuery query) {#enumerateMessageInfo-com.aspose.email.MailQuery-}
```
public final System.Collections.Generic.IGenericEnumerable<MboxMessageInfo> enumerateMessageInfo(MailQuery query)
```


Перечисляет информацию о сообщениях, соответствующую указанному запросу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) используется для фильтрации сообщений. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MboxMessageInfo> - Перечисляемая коллекция экземпляров [MboxMessageInfo](../../com.aspose.email/mboxmessageinfo), соответствующих указанному запросу. Коллекция может быть пустой, если нет совпадающих сообщений.
### enumerateMessageInfo(int startIndex, int count) {#enumerateMessageInfo-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MboxMessageInfo> enumerateMessageInfo(int startIndex, int count)
```


Перечисляет указанное количество записей информации о сообщениях, начиная с заданного индекса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | int | Нулевой (нумерация с нуля) индекс первого сообщения для получения. Если  startIndex  больше или равен общему количеству элементов, генерируется исключение ArgumentOutOfRangeException. |
| count | int | Максимальное количество записей информации о сообщениях для получения. Если установлено значение -1, будут считаны все сообщения, начиная с начального индекса. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MboxMessageInfo> - Перечисляемая коллекция экземпляров [MboxMessageInfo](../../com.aspose.email/mboxmessageinfo), начинающаяся с указанного индекса. Коллекция может быть пустой, если в указанном диапазоне нет сообщений.
### enumerateMessages() {#enumerateMessages--}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages()
```


Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> -  System.Collections.Generic.IEnumerableltTgt , представляющий перечислитель, который перебирает сообщения в хранилище.
### enumerateMessages(EmlLoadOptions options) {#enumerateMessages-com.aspose.email.EmlLoadOptions-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(EmlLoadOptions options)
```


Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | Указывает [EmlLoadOptions](../../com.aspose.email/emlloadoptions) при чтении сообщения из хранилища Mbox. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> -  System.Collections.Generic.IEnumerableltTgt , представляющий перечислитель, который перебирает сообщения в хранилище.
### enumerateMessages(EmlLoadOptions options, MailQuery query) {#enumerateMessages-com.aspose.email.EmlLoadOptions-com.aspose.email.MailQuery-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(EmlLoadOptions options, MailQuery query)
```


Перечисляет почтовые сообщения, соответствующие указанному запросу, используя предоставленные параметры загрузки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | Эти [EmlLoadOptions](../../com.aspose.email/emlloadoptions), указывающие, как следует читать EML. |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) используется для фильтрации сообщений. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - Перечисляемая коллекция экземпляров [MailMessage](../../com.aspose.email/mailmessage), соответствующих указанному запросу. Коллекция может быть пустой, если сообщения не соответствуют.
### enumerateMessages(EmlLoadOptions options, int startIndex, int count) {#enumerateMessages-com.aspose.email.EmlLoadOptions-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(EmlLoadOptions options, int startIndex, int count)
```


Перечисляет указанное количество почтовых сообщений, начиная с заданного индекса, используя предоставленные параметры загрузки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | Эти [EmlLoadOptions](../../com.aspose.email/emlloadoptions), указывающие, как следует загружать файлы EML. |
| startIndex | int | Нулевой (нумерация с нуля) индекс первого сообщения для получения. Если  startIndex  больше или равен общему количеству элементов, генерируется исключение ArgumentOutOfRangeException. |
| count | int | Максимальное количество сообщений для получения. Если установить значение -1, будут прочитаны все сообщения, начиная с начального индекса. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - Перечисляемая коллекция экземпляров [MailMessage](../../com.aspose.email/mailmessage), начинающаяся с указанного индекса. Коллекция может быть пустой, если в указанном диапазоне нет сообщений.
### enumerateMessages(MailQuery query) {#enumerateMessages-com.aspose.email.MailQuery-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(MailQuery query)
```


Перечисляет почтовые сообщения, соответствующие указанному запросу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) используется для фильтрации сообщений. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - Перечисляемая коллекция экземпляров [MailMessage](../../com.aspose.email/mailmessage), соответствующих указанному запросу. Коллекция может быть пустой, если сообщения не соответствуют.
### enumerateMessages(int startIndex, int count) {#enumerateMessages-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(int startIndex, int count)
```


Перечисляет указанное количество почтовых сообщений, начиная с заданного индекса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | int | Нулевой (нумерация с нуля) индекс первого сообщения для получения. Если  startIndex  больше или равен общему количеству элементов, генерируется исключение ArgumentOutOfRangeException. |
| count | int | Максимальное количество сообщений для получения. Если установить значение -1, будут прочитаны все сообщения, начиная с начального индекса. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - Перечисляемая коллекция экземпляров [MailMessage](../../com.aspose.email/mailmessage), начинающаяся с указанного индекса. Коллекция может быть пустой, если в указанном диапазоне нет сообщений.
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
### extractMessage(String id, EmlLoadOptions options) {#extractMessage-java.lang.String-com.aspose.email.EmlLoadOptions-}
```
public final MailMessage extractMessage(String id, EmlLoadOptions options)
```


Получить сообщение из MBOX.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Строковое представление EntryId. |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | Указывает [EmlLoadOptions](../../com.aspose.email/emlloadoptions) при чтении сообщения из хранилища Mbox. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCurrentDataSize() {#getCurrentDataSize--}
```
public final long getCurrentDataSize()
```


Получает количество байтов, считываемых методом ReadNextMessage.

**Returns:**
long
### getEmlCopiedEventHandler() {#getEmlCopiedEventHandler--}
```
public final MimeItemCopyEventHandler getEmlCopiedEventHandler()
```


Событие, происходящее после успешного копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String).

**Returns:**
[MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler)
### getEmlCopyingEventHandler() {#getEmlCopyingEventHandler--}
```
public final MimeItemCopyEventHandler getEmlCopyingEventHandler()
```


Событие, происходящее перед процессом копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String).

**Returns:**
[MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler)
### getMboxFileCreatedEventHandler() {#getMboxFileCreatedEventHandler--}
```
public final NewStorageEventHandler getMboxFileCreatedEventHandler()
```


Событие, происходящее при создании нового файла MBOX во время выполнения метода \#splitInto(long,String).splitInto(long,String).

**Returns:**
[NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler)
### getMboxFileFilledEventHandler() {#getMboxFileFilledEventHandler--}
```
public final NewStorageEventHandler getMboxFileFilledEventHandler()
```


Событие, происходящее после заполнения файла MBOX данными в методе \#splitInto(long,String).splitInto(long,String).

**Returns:**
[NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler)
### getTotalItemsCount() {#getTotalItemsCount--}
```
public int getTotalItemsCount()
```


Возвращает количество сообщений в хранилище.

**Returns:**
int - Возвращает количество сообщений в хранилище.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### nextMessage() {#nextMessage--}
```
public MboxMessageInfo nextMessage()
```


Получает информацию о следующем сообщении.

**Returns:**
[MboxMessageInfo](../../com.aspose.email/mboxmessageinfo) - A [MboxMessageInfo](../../com.aspose.email/mboxmessageinfo) object if it can be read or  **null**  if no more messages are available.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### readNextMessage() {#readNextMessage--}
```
public MailMessage readNextMessage()
```


Считывает следующее сообщение из базового потока хранилища.

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### readNextMessage(EmlLoadOptions options) {#readNextMessage-com.aspose.email.EmlLoadOptions-}
```
public MailMessage readNextMessage(EmlLoadOptions options)
```


Считывает следующее сообщение из базового потока хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | Указывает [EmlLoadOptions](../../com.aspose.email/emlloadoptions) при чтении сообщения из хранилища Mbox. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### readNextMessage(String[] fromMarker) {#readNextMessage-java.lang.String---}
```
public MailMessage readNextMessage(String[] fromMarker)
```


Считывает следующее сообщение из базового потока хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fromMarker | java.lang.String[] | Получает маркер From при разборе файла хранилища MBox. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### readNextMessage(String[] fromMarker, EmlLoadOptions options) {#readNextMessage-java.lang.String---com.aspose.email.EmlLoadOptions-}
```
public MailMessage readNextMessage(String[] fromMarker, EmlLoadOptions options)
```


Считывает следующее сообщение из базового потока хранилища.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fromMarker | java.lang.String[] | Получает маркер From при разборе файла хранилища MBox. |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | Указывает [EmlLoadOptions](../../com.aspose.email/emlloadoptions) при чтении сообщения из хранилища Mbox. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### setEmlCopiedEventHandler(MimeItemCopyEventHandler value) {#setEmlCopiedEventHandler-com.aspose.email.MimeItemCopyEventHandler-}
```
public final void setEmlCopiedEventHandler(MimeItemCopyEventHandler value)
```


Событие, происходящее после успешного копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler) |  |

### setEmlCopyingEventHandler(MimeItemCopyEventHandler value) {#setEmlCopyingEventHandler-com.aspose.email.MimeItemCopyEventHandler-}
```
public final void setEmlCopyingEventHandler(MimeItemCopyEventHandler value)
```


Событие, происходящее перед процессом копирования объекта [MailMessage](../../com.aspose.email/mailmessage) в методе \#splitInto(long,String).splitInto(long,String).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler) |  |

### setMboxFileCreatedEventHandler(NewStorageEventHandler value) {#setMboxFileCreatedEventHandler-com.aspose.email.NewStorageEventHandler-}
```
public final void setMboxFileCreatedEventHandler(NewStorageEventHandler value)
```


Событие, происходящее при создании нового файла MBOX во время выполнения метода \#splitInto(long,String).splitInto(long,String).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler) |  |

### setMboxFileFilledEventHandler(NewStorageEventHandler value) {#setMboxFileFilledEventHandler-com.aspose.email.NewStorageEventHandler-}
```
public final void setMboxFileFilledEventHandler(NewStorageEventHandler value)
```


Событие, происходящее после заполнения файла MBOX данными в методе \#splitInto(long,String).splitInto(long,String).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler) |  |

### splitInto(long chunkSize, String outputPath) {#splitInto-long-java.lang.String-}
```
public final void splitInto(long chunkSize, String outputPath)
```


Разделяет хранилище mbox на части меньшего размера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | long | Приблизительный размер фрагмента в байтах. |
| outputPath | java.lang.String | Путь к папке, где будут создаваться фрагменты. |

### splitInto(long chunkSize, String outputPath, String partFileNamePrefix) {#splitInto-long-java.lang.String-java.lang.String-}
```
public final void splitInto(long chunkSize, String outputPath, String partFileNamePrefix)
```


Разделяет хранилище mbox на части меньшего размера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | long | Приблизительный размер фрагмента в байтах. |
| outputPath | java.lang.String | Путь к папке, где будут создаваться фрагменты. |
| partFileNamePrefix | java.lang.String |  |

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

