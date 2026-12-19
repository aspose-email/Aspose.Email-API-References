---
title: "PersonalStorage"
second_title: "Aspose.Email for Java API Reference"
description: "Обеспечивает возможность доступа и управления файлами PST Personal Storage Table, используемыми Microsoft Outlook."
type: docs
weight: 585
url: /ru/java/com.aspose.email/personalstorage/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class PersonalStorage implements System.IDisposable, Closeable
```

Обеспечивает функциональность доступа и манипулирования файлами PST (Personal Storage Table), используемыми Microsoft Outlook.

Класс PersonalStorage инкапсулирует методы для создания, открытия и работы с содержимым файлов PST, включая электронные письма, встречи, контакты, задачи и другую личную информацию.

Пример:

```

 // Open the PST file by creating an instance of PersonalStorage
 try (PersonalStorage pst = PersonalStorage.fromFile("storage.pst")) {
     // Retrieve the total number of items in the PST file
     int totalItemsCount = pst.getStore().getTotalItemsCount();

     // Write the total items count to the console
     System.out.println("Total items count: " + totalItemsCount);

     // Iterate through each subfolder within the root folder of the PST
     for (FolderInfo folderInfo : pst.getRootFolder().getSubFolders()) {
         // Write the display name of the folder to the console
         System.out.println("Folder: " + folderInfo.getDisplayName());
         // Write the total number of items in the folder to the console
         System.out.println("Total items: " + folderInfo.getContentCount());
         // Write the count of unread items in the folder to the console
         System.out.println("Total unread items: " + folderInfo.getContentUnreadCount());

         // Enumerate through each message in the current folder
         for (MessageInfo messageInfo : folderInfo.enumerateMessages()) {
             // Write the subject of the message to the console
             System.out.println("Subject: " + messageInfo.getSubject());

             // Extract the full message object from the messageInfo
             MapiMessage msg = pst.extractMessage(messageInfo);

             // Save the message as a .msg file, using its subject as the filename
             msg.save(msg.getSubject() + ".msg");
         }
     }
 } catch (Exception e) {
     e.printStackTrace();
 }
 
```
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PersonalStorage(TraversalExceptionsCallback callback)](#PersonalStorage-com.aspose.email.TraversalExceptionsCallback-) | Инициализирует новый экземпляр класса [PersonalStorage](../../com.aspose.email/personalstorage). |
## Поля

| Поле | Описание |
| --- | --- |
| [ItemMoved](#ItemMoved) | Происходит, когда элемент перемещается в другую папку. |
| [StorageProcessed](#StorageProcessed) | Происходит при операциях разделения и объединения, когда создаётся новый фрагмент pst или обрабатывается следующий файл, который должен быть объединён. |
| [StorageProcessing](#StorageProcessing) | Происходит до обработки хранилища. |
## Методы

| Метод | Описание |
| --- | --- |
| [canWrite()](#canWrite--) | Возвращает значение, указывающее, поддерживает ли текущий pst запись. |
| [changeMessage(String entryId, MapiPropertyCollection updatedProperties)](#changeMessage-java.lang.String-com.aspose.email.MapiPropertyCollection-) | Изменяет свойства сообщения. |
| [close()](#close--) |  |
| [convertTo(int format)](#convertTo-int-) | Преобразует текущий объект в указанный формат. |
| [create(System.IO.Stream stream, int version)](#create-com.aspose.ms.System.IO.Stream-int-) | Создаёт PST в потоке. |
| [create(System.IO.Stream stream, int version, boolean leaveStreamOpen)](#create-com.aspose.ms.System.IO.Stream-int-boolean-) | Создаёт PST в потоке. |
| [create(OutputStream stream, int version)](#create-java.io.OutputStream-int-) | Создаёт PST в потоке. |
| [create(OutputStream stream, int version, boolean leaveStreamOpen)](#create-java.io.OutputStream-int-boolean-) | Создаёт PST в потоке. |
| [create(OutputStream stream, int blockSize, int version)](#create-java.io.OutputStream-int-int-) | Создаёт PST в потоке. |
| [create(String fileName, int version)](#create-java.lang.String-int-) | Создаёт новый файл PST с указанным именем файла. |
| [create(SeekableByteChannel channel, int version)](#create-java.nio.channels.SeekableByteChannel-int-) | Создаёт PST в java.nio.channels. |
| [createPredefinedFolder(String name, int defaultFolder)](#createPredefinedFolder-java.lang.String-int-) | Создаёт стандартную папку межличностных сообщений (IPM). |
| [createPredefinedFolder(String name, int defaultFolder, boolean createHierarchy)](#createPredefinedFolder-java.lang.String-int-boolean-) | Создаёт стандартную папку межличностных сообщений (IPM). |
| [deleteItem(String entryId)](#deleteItem-java.lang.String-) | Удаляет элемент (папку или сообщение) по его entryId. |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [enumerateMessages(String entryId)](#enumerateMessages-java.lang.String-) | Предоставляет перечислитель, поддерживающий перебор сообщений в папке. |
| [enumerateMessages(String entryId, int startIndex, int count)](#enumerateMessages-java.lang.String-int-int-) | Предоставляет перечислитель, поддерживающий перебор сообщений в папке. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [extractAttachments(MessageInfo messageInfo)](#extractAttachments-com.aspose.email.MessageInfo-) | Извлекает вложения. |
| [extractAttachments(String entryId)](#extractAttachments-java.lang.String-) | Извлекает вложения. |
| [extractMessage(byte[] entryId)](#extractMessage-byte---) | Получить сообщение из PST. |
| [extractMessage(MessageInfo messageInfo)](#extractMessage-com.aspose.email.MessageInfo-) | Получить сообщение из PST. |
| [extractMessage(String entryId)](#extractMessage-java.lang.String-) | Получить сообщение из PST. |
| [extractProperty(byte[] entryId, long tag)](#extractProperty-byte---long-) | Получает указанное свойство элемента без полного извлечения элемента. |
| [extractRecipients(MessageInfo messageInfo)](#extractRecipients-com.aspose.email.MessageInfo-) | Извлекает получателей. |
| [extractRecipients(String entryId)](#extractRecipients-java.lang.String-) | Извлекает получателей. |
| [findAndExtractSoftDeletedItems()](#findAndExtractSoftDeletedItems--) | Находит и извлекает мягко удалённые сообщения из PST. |
| [findMessages(String parentEntryId)](#findMessages-java.lang.String-) | Находит идентификаторы сообщений для текущей папки. |
| [findSubfolders(String parentEntryId)](#findSubfolders-java.lang.String-) | Находит идентификаторы подпапок для текущей папки. |
| [fromFile(String fileName)](#fromFile-java.lang.String-) | Загрузить PST из файла. |
| [fromFile(String fileName, boolean writable)](#fromFile-java.lang.String-boolean-) | Загрузить PST из файла. |
| [fromFile(String fileName, PersonalStorageLoadOptions loadOptions)](#fromFile-java.lang.String-com.aspose.email.PersonalStorageLoadOptions-) | Загрузить PST из файла. |
| [fromStream(System.IO.Stream stream)](#fromStream-com.aspose.ms.System.IO.Stream-) | Загрузить PST из потока. |
| [fromStream(System.IO.Stream stream, boolean writable)](#fromStream-com.aspose.ms.System.IO.Stream-boolean-) | Загрузить PST из потока. |
| [fromStream(System.IO.Stream stream, PersonalStorageLoadOptions loadOptions)](#fromStream-com.aspose.ms.System.IO.Stream-com.aspose.email.PersonalStorageLoadOptions-) | Загрузить PST из потока. |
| [fromStream(InputStream stream)](#fromStream-java.io.InputStream-) | Загрузить PST из потока. |
| [fromStream(InputStream stream, boolean writable)](#fromStream-java.io.InputStream-boolean-) | Загрузить PST из потока. |
| [fromStream(InputStream stream, PersonalStorageLoadOptions loadOptions)](#fromStream-java.io.InputStream-com.aspose.email.PersonalStorageLoadOptions-) | Загрузить PST из потока. |
| [getCategories()](#getCategories--) | Получает список категорий элементов PST, каждая из которых содержит имя и связанный цвет. |
| [getClass()](#getClass--) |  |
| [getFolderById(byte[] entryId)](#getFolderById-byte---) | Получает личную папку из PST. |
| [getFolderById(String entryIdString)](#getFolderById-java.lang.String-) | Получает личную папку из PST. |
| [getFormat()](#getFormat--) | Получает формат файла. |
| [getParentFolder(byte[] entryId)](#getParentFolder-byte---) | Получает родительскую папку сообщения. |
| [getParentFolder(String entryIdString)](#getParentFolder-java.lang.String-) | Получает родительскую папку сообщения. |
| [getPredefinedFolder(int defaultFolder)](#getPredefinedFolder-int-) | Получает стандартную папку межличностных сообщений (IPM) из PST. |
| [getRootFolder()](#getRootFolder--) | Получает корневую папку PST. |
| [getStore()](#getStore--) | Получает хранилище сообщений PST. |
| [hashCode()](#hashCode--) |  |
| [isUnicode()](#isUnicode--) | Получает значение, указывающее, является ли формат файла PST Unicode. |
| [load(System.IO.Stream stream)](#load-com.aspose.ms.System.IO.Stream-) | Загрузить PST из потока. |
| [load(InputStream stream)](#load-java.io.InputStream-) | Загрузить PST из потока. |
| [load(String fileName)](#load-java.lang.String-) | Загрузить PST из файла. |
| [mergeWith(InputStream[] sourceStreams)](#mergeWith-java.io.InputStream---) | Объединяет хранилище pst с одним или несколькими другими потоками pst. |
| [mergeWith(String[] sourceFileNames)](#mergeWith-java.lang.String---) | Объединяет хранилище pst с одним или несколькими другими файлами pst. |
| [moveItem(FolderInfo folder, FolderInfo newFolder)](#moveItem-com.aspose.email.FolderInfo-com.aspose.email.FolderInfo-) | Перемещает указанную папку в новую родительскую папку в текущем pst. |
| [moveItem(MessageInfo message, FolderInfo newFolder)](#moveItem-com.aspose.email.MessageInfo-com.aspose.email.FolderInfo-) | Перемещает указанное сообщение в новую папку в текущем pst. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [saveAs(OutputStream stream, int format)](#saveAs-java.io.OutputStream-int-) | Сохраняет текущий объект в указанный формат файла в потоке. |
| [saveAs(String fileName, int format)](#saveAs-java.lang.String-int-) | Сохраняет текущий объект в указанный формат файла в другом файле. |
| [saveMessageToFile(String entryId, String fileName)](#saveMessageToFile-java.lang.String-java.lang.String-) | saveMessageToFile. |
| [saveMessageToStream(String entryId, OutputStream stream)](#saveMessageToStream-java.lang.String-java.io.OutputStream-) | Сохраняет сообщение с указанным entryID в поток. |
| [splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String path)](#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-) | Разделяет хранилище pst на основе критериев. |
| [splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String partFileNamePrefix, String path)](#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-java.lang.String-) | Разделяет хранилище pst на основе критериев. |
| [splitInto(long chunkSize, String path)](#splitInto-long-java.lang.String-) | Разделяет хранилище pst на части меньшего размера. |
| [splitInto(long chunkSize, String partFileNamePrefix, String path)](#splitInto-long-java.lang.String-java.lang.String-) | Разделяет хранилище pst на части меньшего размера. |
| [toString()](#toString--) |  |
| [tryToGetFolderById(String entryIdString, FolderInfo[] folder)](#tryToGetFolderById-java.lang.String-com.aspose.email.FolderInfo---) | Получает папку, связанную с указанным entry ID. |
| [tryToSaveMessage(String entryId, OutputStream stream)](#tryToSaveMessage-java.lang.String-java.io.OutputStream-) | Сохраняет сообщение с указанным entryID в поток. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PersonalStorage(TraversalExceptionsCallback callback) {#PersonalStorage-com.aspose.email.TraversalExceptionsCallback-}
```
public PersonalStorage(TraversalExceptionsCallback callback)
```


Инициализирует новый экземпляр класса [PersonalStorage](../../com.aspose.email/personalstorage). Позволяет установить метод обратного вызова для обработки исключений, возникающих во время обхода PST.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | [TraversalExceptionsCallback](../../com.aspose.email/traversalexceptionscallback) | Обратный вызов исключения. |

### ItemMoved {#ItemMoved}
```
public final Event<ItemMovedEventHandler> ItemMoved
```


Происходит, когда элемент перемещается в другую папку.

### StorageProcessed {#StorageProcessed}
```
public final Event<StorageProcessedEventHandler> StorageProcessed
```


Происходит при операциях разделения и объединения, когда создаётся новый фрагмент pst или обрабатывается следующий файл, который должен быть объединён.

### StorageProcessing {#StorageProcessing}
```
public final Event<StorageProcessingEventHandler> StorageProcessing
```


Происходит до обработки хранилища. Событие вызывается перед обработкой следующего хранилища при операциях объединения или разделения.

### canWrite() {#canWrite--}
```
public final boolean canWrite()
```


Возвращает значение, указывающее, поддерживает ли текущий pst запись.

**Returns:**
boolean
### changeMessage(String entryId, MapiPropertyCollection updatedProperties) {#changeMessage-java.lang.String-com.aspose.email.MapiPropertyCollection-}
```
public final void changeMessage(String entryId, MapiPropertyCollection updatedProperties)
```


Изменяет свойства сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Идентификатор записи сообщения. |
| updatedProperties | [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection) | Обновленные свойства. |

### close() {#close--}
```
public void close()
```




### convertTo(int format) {#convertTo-int-}
```
public final void convertTo(int format)
```


Преобразует текущий объект в указанный формат.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | format | int | Формат файла (FileFormat), в который нужно преобразовать текущий объект. |

--------------------

Используется для быстрой конвертации OST в PST. Метод не поддерживает конвертацию OST, созданных в MS Office 2013 и более поздних версиях. Чтобы конвертировать OST более новой версии, создайте новый PST и используйте метод \#mergeWith(Stream[]).mergeWith(Stream[]) method. |

### create(System.IO.Stream stream, int version) {#create-com.aspose.ms.System.IO.Stream-int-}
```
public static PersonalStorage create(System.IO.Stream stream, int version)
```


Создаёт PST в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Поток, в котором создаётся PST. |
|  | версия | int | Версия файла PST. |

--------------------

Примечание: сейчас поддерживается только создание файлов версии Unicode. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(System.IO.Stream stream, int version, boolean leaveStreamOpen) {#create-com.aspose.ms.System.IO.Stream-int-boolean-}
```
public static PersonalStorage create(System.IO.Stream stream, int version, boolean leaveStreamOpen)
```


Создаёт PST в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Поток, в котором создаётся PST. |
| версия | int | Версия файла PST. |
|  | leaveStreamOpen | boolean | Оставлять поток открытым, когда PersonalStorage освобождается. |

--------------------

Примечание: сейчас поддерживается только создание файлов версии Unicode. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(OutputStream stream, int version) {#create-java.io.OutputStream-int-}
```
public static PersonalStorage create(OutputStream stream, int version)
```


Создаёт PST в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток, в котором создаётся PST. |
|  | версия | int | Версия файла PST. |

--------------------

Примечание: сейчас поддерживается только создание файлов версии Unicode. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(OutputStream stream, int version, boolean leaveStreamOpen) {#create-java.io.OutputStream-int-boolean-}
```
public static PersonalStorage create(OutputStream stream, int version, boolean leaveStreamOpen)
```


Создаёт PST в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток, в котором создаётся PST. |
| версия | int | Версия файла PST. |
|  | leaveStreamOpen | boolean | Оставлять поток открытым, когда PersonalStorage освобождается. |

--------------------

Примечание: сейчас поддерживается только создание файлов версии Unicode. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(OutputStream stream, int blockSize, int version) {#create-java.io.OutputStream-int-int-}
```
public static PersonalStorage create(OutputStream stream, int blockSize, int version)
```


Создаёт PST в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток, в котором создаётся PST. |
| blockSize | int | Оптимальный размер блока для расширения кэш‑буфера (в байтах). |
|  | версия | int | Версия файла PST. |

--------------------

Примечание: сейчас поддерживается только создание файлов версии Unicode. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(String fileName, int version) {#create-java.lang.String-int-}
```
public static PersonalStorage create(String fileName, int version)
```


Создаёт новый файл PST с указанным именем файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Полное имя файла. |
|  | версия | int | Версия файла PST. |

--------------------

Примечание: сейчас поддерживается только создание файлов версии Unicode. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(SeekableByteChannel channel, int version) {#create-java.nio.channels.SeekableByteChannel-int-}
```
public static PersonalStorage create(SeekableByteChannel channel, int version)
```


Создаёт PST в java.nio.channels.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| channel | java.nio.channels.SeekableByteChannel | java.nio.channel, в котором создаётся PST. |
|  | версия | int | Версия файла PST. |

--------------------

Примечание: сейчас поддерживается только создание файлов версии Unicode. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### createPredefinedFolder(String name, int defaultFolder) {#createPredefinedFolder-java.lang.String-int-}
```
public final FolderInfo createPredefinedFolder(String name, int defaultFolder)
```


Создаёт стандартную папку межличностных сообщений (IPM).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя папки. |
| defaultFolder | int | Значение перечисления [StandardIpmFolder](../../com.aspose.email/standardipmfolder). |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A [FolderInfo](../../com.aspose.email/folderinfo) object that represents a standard IPM folder.
### createPredefinedFolder(String name, int defaultFolder, boolean createHierarchy) {#createPredefinedFolder-java.lang.String-int-boolean-}
```
public final FolderInfo createPredefinedFolder(String name, int defaultFolder, boolean createHierarchy)
```


Создаёт стандартную папку межличностных сообщений (IPM).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя папки. |
| defaultFolder | int | Значение перечисления [StandardIpmFolder](../../com.aspose.email/standardipmfolder). |
| createHierarchy | boolean | Если установить в  true , можно создать иерархию папок, используя строковую нотацию. Обратный слеш ('\\') используется в качестве разделителя пути. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A [FolderInfo](../../com.aspose.email/folderinfo) object that represents a standard IPM folder.
### deleteItem(String entryId) {#deleteItem-java.lang.String-}
```
public final void deleteItem(String entryId)
```


Удаляет элемент (папку или сообщение) по его entryId.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String |  |

### dispose() {#dispose--}
```
public final void dispose()
```


Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

### enumerateMessages(String entryId) {#enumerateMessages-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages(String entryId)
```


Предоставляет перечислитель, поддерживающий перебор сообщений в папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Строка, представляющая идентификатор записи родительской папки. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> -  System.Collections.Generic.IEnumerableltTgt, который представляет перечислитель, проходящий по сообщениям в папке.
### enumerateMessages(String entryId, int startIndex, int count) {#enumerateMessages-java.lang.String-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages(String entryId, int startIndex, int count)
```


Предоставляет перечислитель, поддерживающий перебор сообщений в папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Строка, представляющая идентификатор записи родительской папки. |
| startIndex | int | Индекс начального сообщения. |
| count | int | Количество сообщений, которые будут получены. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> -  System.Collections.Generic.IEnumerableltTgt, который представляет перечислитель, проходящий по сообщениям в папке.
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
### extractAttachments(MessageInfo messageInfo) {#extractAttachments-com.aspose.email.MessageInfo-}
```
public final MapiAttachmentCollection extractAttachments(MessageInfo messageInfo)
```


Извлекает вложения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | [MessageInfo](../../com.aspose.email/messageinfo) | Информация о сообщении. |

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) - The [MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) that represents the collection of attachments.
### extractAttachments(String entryId) {#extractAttachments-java.lang.String-}
```
public final MapiAttachmentCollection extractAttachments(String entryId)
```


Извлекает вложения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Идентификатор записи сообщения. |

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) - The [MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) that represents the collection of attachments.
### extractMessage(byte[] entryId) {#extractMessage-byte---}
```
public final MapiMessage extractMessage(byte[] entryId)
```


Получить сообщение из PST.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | byte[] | EntryId сообщения. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A MapiMessage object.
### extractMessage(MessageInfo messageInfo) {#extractMessage-com.aspose.email.MessageInfo-}
```
public final MapiMessage extractMessage(MessageInfo messageInfo)
```


Получить сообщение из PST.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | [MessageInfo](../../com.aspose.email/messageinfo) | Объект MessageInfo, представляющий информацию о сообщении. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A MapiMessage object.
### extractMessage(String entryId) {#extractMessage-java.lang.String-}
```
public final MapiMessage extractMessage(String entryId)
```


Получить сообщение из PST.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Строковое представление EntryId. |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A MapiMessage object.
### extractProperty(byte[] entryId, long tag) {#extractProperty-byte---long-}
```
public final MapiProperty extractProperty(byte[] entryId, long tag)
```


Получает указанное свойство элемента без полного извлечения элемента.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | byte[] | Идентификатор записи элемента. |
|  | tag | long | Тег свойства. |

--------------------

Если свойство не найдено, возвращается null. |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - The MapiProperty.
### extractRecipients(MessageInfo messageInfo) {#extractRecipients-com.aspose.email.MessageInfo-}
```
public final MapiRecipientCollection extractRecipients(MessageInfo messageInfo)
```


Извлекает получателей.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | [MessageInfo](../../com.aspose.email/messageinfo) | Информация о сообщении. |

**Returns:**
[MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) - The [MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) that represents the collection of recipients.
### extractRecipients(String entryId) {#extractRecipients-java.lang.String-}
```
public final MapiRecipientCollection extractRecipients(String entryId)
```


Извлекает получателей.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Идентификатор записи сообщения. |

**Returns:**
[MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) - The [MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) that represents the collection of recipients.
### findAndExtractSoftDeletedItems() {#findAndExtractSoftDeletedItems--}
```
public final System.Collections.Generic.IGenericList<RestoredItemEntry> findAndExtractSoftDeletedItems()
```


Находит и извлекает мягко удалённые сообщения из PST.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.RestoredItemEntry> - Список объектов [RestoredItemEntry](../../com.aspose.email/restoreditementry), каждый из которых содержит мягко удалённое сообщение и идентификатор папки, в которой оно изначально находилось.
### findMessages(String parentEntryId) {#findMessages-java.lang.String-}
```
public final System.Collections.Generic.IGenericList<String> findMessages(String parentEntryId)
```


Находит идентификаторы сообщений для текущей папки. Это может быть полезно при чтении повреждённого pst, когда методы GetContents и EnumerateMessages могут вызвать исключение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentEntryId | java.lang.String | Идентификатор записи родительской папки. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<java.lang.String> - Коллекция идентификаторов записей.
### findSubfolders(String parentEntryId) {#findSubfolders-java.lang.String-}
```
public final System.Collections.Generic.IGenericList<String> findSubfolders(String parentEntryId)
```


Находит идентификаторы подпапок для текущей папки. Это может быть полезно при чтении повреждённого pst, когда методы GetSubfolders и EnumerateFolders могут вызвать исключение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| parentEntryId | java.lang.String | Идентификатор записи родительской папки. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<java.lang.String> - Коллекция идентификаторов записей.
### fromFile(String fileName) {#fromFile-java.lang.String-}
```
public static PersonalStorage fromFile(String fileName)
```


Загрузить PST из файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | fileName | java.lang.String | Имя файла .pst. |

--------------------

По умолчанию pst будет поддерживать запись. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromFile(String fileName, boolean writable) {#fromFile-java.lang.String-boolean-}
```
public static PersonalStorage fromFile(String fileName, boolean writable)
```


Загрузить PST из файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла .pst. |
| writable | boolean | если установлено  true , то файл pst будет поддерживать запись, иначе он будет открыт в режиме только для чтения. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromFile(String fileName, PersonalStorageLoadOptions loadOptions) {#fromFile-java.lang.String-com.aspose.email.PersonalStorageLoadOptions-}
```
public static PersonalStorage fromFile(String fileName, PersonalStorageLoadOptions loadOptions)
```


Загрузить PST из файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла .pst. |
| loadOptions | [PersonalStorageLoadOptions](../../com.aspose.email/personalstorageloadoptions) | Параметры загрузки. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(System.IO.Stream stream) {#fromStream-com.aspose.ms.System.IO.Stream-}
```
public static PersonalStorage fromStream(System.IO.Stream stream)
```


Загрузить PST из потока.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | stream | com.aspose.ms.System.IO.Stream | Объект System.IO.Stream. |

--------------------

По умолчанию pst будет поддерживать запись. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(System.IO.Stream stream, boolean writable) {#fromStream-com.aspose.ms.System.IO.Stream-boolean-}
```
public static PersonalStorage fromStream(System.IO.Stream stream, boolean writable)
```


Загрузить PST из потока.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Объект System.IO.Stream. |
| writable | boolean | если установлено  true , то файл pst будет поддерживать запись, иначе он будет открыт в режиме только для чтения. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(System.IO.Stream stream, PersonalStorageLoadOptions loadOptions) {#fromStream-com.aspose.ms.System.IO.Stream-com.aspose.email.PersonalStorageLoadOptions-}
```
public static PersonalStorage fromStream(System.IO.Stream stream, PersonalStorageLoadOptions loadOptions)
```


Загрузить PST из потока.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Объект System.IO.Stream. |
| loadOptions | [PersonalStorageLoadOptions](../../com.aspose.email/personalstorageloadoptions) | Параметры загрузки. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(InputStream stream) {#fromStream-java.io.InputStream-}
```
public static PersonalStorage fromStream(InputStream stream)
```


Загрузить PST из потока.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | stream | java.io.InputStream | Объект System.IO.Stream. |

--------------------

По умолчанию pst будет поддерживать запись. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(InputStream stream, boolean writable) {#fromStream-java.io.InputStream-boolean-}
```
public static PersonalStorage fromStream(InputStream stream, boolean writable)
```


Загрузить PST из потока.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Объект System.IO.Stream. |
| writable | boolean | если установлено  true , то файл pst будет поддерживать запись, иначе он будет открыт в режиме только для чтения. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(InputStream stream, PersonalStorageLoadOptions loadOptions) {#fromStream-java.io.InputStream-com.aspose.email.PersonalStorageLoadOptions-}
```
public static PersonalStorage fromStream(InputStream stream, PersonalStorageLoadOptions loadOptions)
```


Загрузить PST из потока.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Объект System.IO.Stream. |
| loadOptions | [PersonalStorageLoadOptions](../../com.aspose.email/personalstorageloadoptions) | Параметры загрузки. |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### getCategories() {#getCategories--}
```
public final List<PstItemCategory> getCategories()
```


Получает список категорий элементов PST, каждая из которых содержит имя и связанный цвет.

**Returns:**
java.util.List<com.aspose.email.PstItemCategory> - Список\\{PstItemCategory\\}, содержащий все доступные категории. Список будет непустым, если в хранилище есть хотя бы один элемент с назначенной категорией. Если категории не найдены или произошла ошибка, список может быть пустым.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFolderById(byte[] entryId) {#getFolderById-byte---}
```
public final FolderInfo getFolderById(byte[] entryId)
```


Получает личную папку из PST.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | byte[] | Идентификатор записи. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A FolderInfo object.
### getFolderById(String entryIdString) {#getFolderById-java.lang.String-}
```
public final FolderInfo getFolderById(String entryIdString)
```


Получает личную папку из PST.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdString | java.lang.String | Строковое представление идентификатора записи. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A FolderInfo object.
### getFormat() {#getFormat--}
```
public final int getFormat()
```


Получает формат файла.

Значение: [FileFormat](../../com.aspose.email/fileformat), указывающий формат файла.

--------------------

Форматы файлов .pst и .ost теперь поддерживаются.

**Returns:**
int
### getParentFolder(byte[] entryId) {#getParentFolder-byte---}
```
public final FolderInfo getParentFolder(byte[] entryId)
```


Получает родительскую папку сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | byte[] | Идентификатор записи сообщения или папки. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The parent folder[FolderInfo](../../com.aspose.email/folderinfo) of message.
### getParentFolder(String entryIdString) {#getParentFolder-java.lang.String-}
```
public final FolderInfo getParentFolder(String entryIdString)
```


Получает родительскую папку сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdString | java.lang.String | Строковое представление идентификатора записи сообщения или папки. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The parent folder[FolderInfo](../../com.aspose.email/folderinfo) of message.
### getPredefinedFolder(int defaultFolder) {#getPredefinedFolder-int-}
```
public final FolderInfo getPredefinedFolder(int defaultFolder)
```


Получает стандартную папку межличностных сообщений (IPM) из PST. Outlook может создавать несколько папок по умолчанию, таких как Исходящие, Удалённые элементы, Отправленные элементы и т.д.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| defaultFolder | int | Значение перечисления [StandardIpmFolder](../../com.aspose.email/standardipmfolder). |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A [FolderInfo](../../com.aspose.email/folderinfo) object that represents a standard IPM folder.
### getRootFolder() {#getRootFolder--}
```
public final FolderInfo getRootFolder()
```


Получает корневую папку PST.

Значение: [FolderInfo](../../com.aspose.email/folderinfo), представляющий корневую папку.

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo)
### getStore() {#getStore--}
```
public final MessageStore getStore()
```


Получает хранилище сообщений PST.

Значение: [MessageStore](../../com.aspose.email/messagestore), который примерно соответствует верхней части почтового ящика.

**Returns:**
[MessageStore](../../com.aspose.email/messagestore)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isUnicode() {#isUnicode--}
```
public final boolean isUnicode()
```


Получает значение, указывающее, является ли формат файла PST Unicode. Существует две версии формата файла PST: Unicode и ANSI.

**Returns:**
boolean
### load(System.IO.Stream stream) {#load-com.aspose.ms.System.IO.Stream-}
```
public final boolean load(System.IO.Stream stream)
```


Загружает PST из потока. Этот метод используется, когда объект PersonalStorage создаётся с помощью конструктора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Объект System.IO.Stream. |

**Returns:**
boolean
### load(InputStream stream) {#load-java.io.InputStream-}
```
public final boolean load(InputStream stream)
```


Загружает PST из потока. Этот метод используется, когда объект PersonalStorage создаётся с помощью конструктора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Объект System.IO.Stream. |

**Returns:**
boolean — «true», если файл был успешно загружен и дальнейшее обход возможен; иначе — false.
### load(String fileName) {#load-java.lang.String-}
```
public final boolean load(String fileName)
```


Загружает PST из файла. Этот метод используется, когда объект PersonalStorage создаётся с помощью конструктора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла .pst. |

**Returns:**
boolean — «true», если файл был успешно загружен и дальнейшее обход возможен; иначе — false.
### mergeWith(InputStream[] sourceStreams) {#mergeWith-java.io.InputStream---}
```
public final void mergeWith(InputStream[] sourceStreams)
```


Объединяет хранилище pst с одним или несколькими другими pst‑потоками. Таким образом, объединённый поток является источником.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceStreams | java.io.InputStream[] | Исходные потоки. |

### mergeWith(String[] sourceFileNames) {#mergeWith-java.lang.String---}
```
public final void mergeWith(String[] sourceFileNames)
```


Объединяет хранилище pst с одним или несколькими другими pst‑файлами. Таким образом, объединённые файлы являются источниками.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFileNames | java.lang.String[] | Имена исходных файлов. |

### moveItem(FolderInfo folder, FolderInfo newFolder) {#moveItem-com.aspose.email.FolderInfo-com.aspose.email.FolderInfo-}
```
public final void moveItem(FolderInfo folder, FolderInfo newFolder)
```


Перемещает указанную папку в новую родительскую папку в текущем pst.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | [FolderInfo](../../com.aspose.email/folderinfo) | Папка для перемещения. |
| newFolder | [FolderInfo](../../com.aspose.email/folderinfo) | Новая родительская папка. |

### moveItem(MessageInfo message, FolderInfo newFolder) {#moveItem-com.aspose.email.MessageInfo-com.aspose.email.FolderInfo-}
```
public final void moveItem(MessageInfo message, FolderInfo newFolder)
```


Перемещает указанное сообщение в новую папку в текущем pst.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MessageInfo](../../com.aspose.email/messageinfo) | Сообщение для перемещения. |
| newFolder | [FolderInfo](../../com.aspose.email/folderinfo) | Новая папка для сообщения. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### saveAs(OutputStream stream, int format) {#saveAs-java.io.OutputStream-int-}
```
public final void saveAs(OutputStream stream, int format)
```


Сохраняет текущий объект в указанный формат файла в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток для сохранения. |
|  | format | int | Необходимо использовать [FileFormat](../../com.aspose.email/fileformat). |

--------------------

Используется для быстрой конвертации OST в PST. Метод не поддерживает конвертацию OST, созданных в MS Office 2013 и более поздних версиях. Чтобы конвертировать OST более новой версии, создайте новый PST и используйте метод \#mergeWith(Stream[]).mergeWith(Stream[]) method. |

### saveAs(String fileName, int format) {#saveAs-java.lang.String-int-}
```
public final void saveAs(String fileName, int format)
```


Сохраняет текущий объект в указанный формат файла в другом файле.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла для сохранения. |
|  | format | int | [FileFormat](../../com.aspose.email/fileformat) необходимо использовать при сохранении файла. |

--------------------

Он используется для быстрой конвертации OST в PST. Метод не поддерживает конвертацию OST, созданных MS Office 2013 и более поздними версиями. Чтобы конвертировать OST более новой версии, создайте новый PST и используйте метод \#mergeWith(String[]).mergeWith(String[]) . |

### saveMessageToFile(String entryId, String fileName) {#saveMessageToFile-java.lang.String-java.lang.String-}
```
public void saveMessageToFile(String entryId, String fileName)
```


saveMessageToFile.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | объект java.lang.String. |
| fileName | java.lang.String | объект java.lang.String. |

### saveMessageToStream(String entryId, OutputStream stream) {#saveMessageToStream-java.lang.String-java.io.OutputStream-}
```
public final void saveMessageToStream(String entryId, OutputStream stream)
```


Сохраняет сообщение с указанным entryID в поток.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Идентификатор записи. |
| stream | java.io.OutputStream | Поток для записи. |

### splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String path) {#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-}
```
public final void splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String path)
```


Разделяет хранилище pst на основе критериев.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| criteria | com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MailQuery> | Коллекция [MailQuery](../../com.aspose.email/mailquery), представляющая критерии разбиения pst. |
| путь | java.lang.String | Путь к папке, где будут создаваться фрагменты. |

### splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String partFileNamePrefix, String path) {#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-java.lang.String-}
```
public final void splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String partFileNamePrefix, String path)
```


Разделяет хранилище pst на основе критериев.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| criteria | com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MailQuery> | Коллекция [MailQuery](../../com.aspose.email/mailquery), представляющая критерии разбиения pst. |
| partFileNamePrefix | java.lang.String | Префикс, который будет добавлен к имени файла каждой части pst. Если указан, префикс будет добавлен в начало каждого имени файла. Если не указан (null или пустой), части pst будут созданы без префикса. Имена файлов pst формируются по следующему шаблону: \{prefix\}\_part\{number\}.pst - \{prefix\}: Префикс имени файла, предоставленный параметром partFileNamePrefix. Если не указан, эта часть будет опущена. - \{number\}: Номер файла фрагмента. |
| путь | java.lang.String | Путь к папке, где будут создаваться фрагменты. |

### splitInto(long chunkSize, String path) {#splitInto-long-java.lang.String-}
```
public final void splitInto(long chunkSize, String path)
```


Разделяет хранилище pst на части меньшего размера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | long | Приблизительный размер фрагмента в байтах. |
| путь | java.lang.String | Путь к папке, где будут создаваться фрагменты. |

### splitInto(long chunkSize, String partFileNamePrefix, String path) {#splitInto-long-java.lang.String-java.lang.String-}
```
public final void splitInto(long chunkSize, String partFileNamePrefix, String path)
```


Разделяет хранилище pst на части меньшего размера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | long | Приблизительный размер фрагмента в байтах. |
|  | partFileNamePrefix | java.lang.String | Префикс, который будет добавлен к имени файла каждой части pst. Если указан, префикс будет добавлен в начало каждого имени файла. Если не указан (null или пустой), части pst будут созданы без префикса. |

--------------------

Имена файлов pst формируются по следующему шаблону: \{prefix\}\_part\{number\}.pst - \{prefix\}: Префикс имени файла, предоставленный параметром partFileNamePrefix. Если не указан, эта часть будет опущена. - \{number\}: Номер файла фрагмента. |
| путь | java.lang.String | Путь к папке, где будут создаваться фрагменты. |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### tryToGetFolderById(String entryIdString, FolderInfo[] folder) {#tryToGetFolderById-java.lang.String-com.aspose.email.FolderInfo---}
```
public final boolean tryToGetFolderById(String entryIdString, FolderInfo[] folder)
```


Получает папку, связанную с указанным entry ID.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdString | java.lang.String | Строка, представляющая идентификатор записи. |
| folder | [FolderInfo\[\]](../../com.aspose.email/folderinfo) | Когда этот метод возвращает true, содержит объект [FolderInfo](../../com.aspose.email/folderinfo), связанный с указанным идентификатором. |

**Returns:**
boolean — true, если папка успешно найдена; иначе false.
### tryToSaveMessage(String entryId, OutputStream stream) {#tryToSaveMessage-java.lang.String-java.io.OutputStream-}
```
public final SaveResult tryToSaveMessage(String entryId, OutputStream stream)
```


Сохраняет сообщение с указанным entryID в поток.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Идентификатор записи. |
| stream | java.io.OutputStream | Поток для записи. |

**Returns:**
[SaveResult](../../com.aspose.email/saveresult) - The [SaveResult](../../com.aspose.email/saveresult) that represents the result of item saving.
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

