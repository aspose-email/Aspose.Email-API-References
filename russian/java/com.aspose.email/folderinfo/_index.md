---
title: "FolderInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет информацию о личной папке в PST."
type: docs
weight: 257
url: /ru/java/com.aspose.email/folderinfo/
---

**Inheritance:**
java.lang.Object
```
public final class FolderInfo
```

Представляет информацию о личной папке в PST.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FolderInfo()](#FolderInfo--) | Инициализирует новый экземпляр класса [FolderInfo](../../com.aspose.email/folderinfo). |
## Поля

| Поле | Описание |
| --- | --- |
| [ItemMoved](#ItemMoved) | Происходит, когда элемент перемещается в другую папку. |
| [MessageAdded](#MessageAdded) | Происходит, когда сообщение добавляется в текущую папку. |
## Методы

| Метод | Описание |
| --- | --- |
| [addFile(String fileName, String messageClass)](#addFile-java.lang.String-java.lang.String-) | Добавляет файл в папку pst. |
| [addMapiMessageItem(IMapiMessageItem item)](#addMapiMessageItem-com.aspose.email.IMapiMessageItem-) | Добавляет объект IMapiMessageItem в папку. |
| [addMessage(MapiMessage message)](#addMessage-com.aspose.email.MapiMessage-) | Добавляет новое сообщение в папку. |
| [addMessages(Iterable<MapiMessage> messages)](#addMessages-java.lang.Iterable-com.aspose.email.MapiMessage--) | Обеспечивает добавление сообщений в пакетном режиме. |
| [addSubFolder(String name)](#addSubFolder-java.lang.String-) | Добавляет новую подпапку. |
| [addSubFolder(String name, boolean createHierarchy)](#addSubFolder-java.lang.String-boolean-) | Добавляет новую подпапку. |
| [addSubFolder(String name, FolderCreationOptions creationOptions)](#addSubFolder-java.lang.String-com.aspose.email.FolderCreationOptions-) | Добавляет подпапку с указанным именем в текущую папку, используя предоставленные параметры создания. |
| [addSubFolder(String name, String containerClass)](#addSubFolder-java.lang.String-java.lang.String-) | Добавляет новую подпапку. |
| [changeContainerClass(String containerClass)](#changeContainerClass-java.lang.String-) | Изменяет класс контейнера. |
| [changeDisplayName(String newName)](#changeDisplayName-java.lang.String-) | Изменяет отображаемое имя. |
| [changeMessages(MapiPropertyCollection updatedProperties)](#changeMessages-com.aspose.email.MapiPropertyCollection-) | Изменяет все сообщения в папке. |
| [changeMessages(Iterable<String> entryIdCollection, MapiPropertyCollection updatedProperties)](#changeMessages-java.lang.Iterable-java.lang.String--com.aspose.email.MapiPropertyCollection-) | Изменяет сообщения в папке. |
| [deleteChildItem(byte[] entryId)](#deleteChildItem-byte---) | Удаляет элемент (папку или сообщение) по его entryId. |
| [deleteChildItems(Iterable<String> entryIdCollection)](#deleteChildItems-java.lang.Iterable-java.lang.String--) | Удаляет дочерние сообщения. |
| [enumerateFolders()](#enumerateFolders--) | Предоставляет перечислитель, который поддерживает итерацию подпапок в папке. |
| [enumerateFolders(int kind)](#enumerateFolders-int-) | Предоставляет перечислитель, который поддерживает итерацию подпапок в папке. |
| [enumerateMapiMessages()](#enumerateMapiMessages--) | Предоставляет перечислитель, поддерживающий перебор сообщений в папке. |
| [enumerateMessageObjects()](#enumerateMessageObjects--) | Предоставляет перечислитель, поддерживающий перебор сообщений в папке. |
| [enumerateMessages()](#enumerateMessages--) | Получает объекты [MessageInfo](../../com.aspose.email/messageinfo) из папки. |
| [enumerateMessages(MailQuery mailQuery)](#enumerateMessages-com.aspose.email.MailQuery-) | Получает коллекцию объектов [MessageInfo](../../com.aspose.email/messageinfo), соответствующих указанному запросу. |
| [enumerateMessages(int kind)](#enumerateMessages-int-) | Получает коллекцию объектов [MessageInfo](../../com.aspose.email/messageinfo) указанного типа. |
| [enumerateMessages(int startIndex, int count)](#enumerateMessages-int-int-) | Получает коллекцию объектов [MessageInfo](../../com.aspose.email/messageinfo), начиная с определённого индекса и ограниченную указанным количеством. |
| [enumerateMessagesEntryId()](#enumerateMessagesEntryId--) | Перечисляет entryID сообщений. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getContainerClass()](#getContainerClass--) | Получает класс контейнера объекта папки. |
| [getContentCount()](#getContentCount--) | Получает общее количество элементов в папке. |
| [getContentUnreadCount()](#getContentUnreadCount--) | Получает количество непрочитанных элементов в папке. |
|  | [getContents()](#getContents--) | Получить коллекцию сообщений. |
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo), такой как тема, отправитель, получатели. |
|  | [getContents(boolean tryToReadCorruptedContents)](#getContents-boolean-) | Получить коллекцию сообщений. |
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo), такой как тема, отправитель, получатели. |
|  | [getContents(MailQuery query)](#getContents-com.aspose.email.MailQuery-) | Получить коллекцию сообщений. |
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo), такой как тема, отправитель, получатели. |
|  | [getContents(MailQuery query, int startIndex, int count)](#getContents-com.aspose.email.MailQuery-int-int-) | Получить коллекцию сообщений. |
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo), такой как тема, отправитель, получатели. |
|  | [getContents(int kind)](#getContents-int-) | Получить коллекцию сообщений. |
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo), такой как тема, отправитель, получатели. |
|  | [getContents(int startIndex, int count)](#getContents-int-int-) | Получает коллекцию сообщений. |
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo), такой как тема, отправитель, получатели. |
| [getDisplayName()](#getDisplayName--) | Получает отображаемое имя папки. |
| [getEntryId()](#getEntryId--) | Получает идентификатор записи. |
| [getEntryIdString()](#getEntryIdString--) | Получает строковое представление идентификатора записи. |
| [getLastModificationTime()](#getLastModificationTime--) | Получает время последнего изменения. |
| [getPredefinedType(boolean getForTopLevelParent)](#getPredefinedType-boolean-) | Получает тип предопределённой папки. |
| [getProperties()](#getProperties--) | Получает свойства папки. |
| [getSubFolder(String name)](#getSubFolder-java.lang.String-) | Получить подпапку. |
| [getSubFolder(String name, boolean ignoreCase)](#getSubFolder-java.lang.String-boolean-) | Получает подпапку. |
| [getSubFolder(String name, boolean ignoreCase, boolean handlePathSeparator)](#getSubFolder-java.lang.String-boolean-boolean-) | Получает подпапку с указанным именем из текущей папки. |
| [getSubFolders()](#getSubFolders--) | Получает коллекцию подпапок. |
| [getSubFolders(MailQuery query)](#getSubFolders-com.aspose.email.MailQuery-) | Получает коллекцию подпапок. |
| [getSubFolders(int kind)](#getSubFolders-int-) | Получает коллекцию подпапок. |
| [hasSubFolders()](#hasSubFolders--) | Получает значение, указывающее, имеет ли объект Folder какие-либо подпапки. |
| [hashCode()](#hashCode--) |  |
| [mergeWith(FolderInfo sourceFolder)](#mergeWith-com.aspose.email.FolderInfo-) | Объединяет папку с папкой из другого PST. |
| [mergeWith(FolderInfo sourceFolder, boolean recursiveHandler)](#mergeWith-com.aspose.email.FolderInfo-boolean-) | Объединяет папку с папкой из другого PST. |
| [moveContents(FolderInfo newFolder)](#moveContents-com.aspose.email.FolderInfo-) | Перемещает содержимое в новую папку. |
| [moveSubfolders(FolderInfo newFolder)](#moveSubfolders-com.aspose.email.FolderInfo-) | Перемещает подпапки в новую родительскую папку. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [retrieveFullPath()](#retrieveFullPath--) | Получает полный путь к папке внутри PST‑файла. |
| [toString()](#toString--) |  |
| [updateMessage(String entryId, MapiMessageItemBase updatedMessage)](#updateMessage-java.lang.String-com.aspose.email.MapiMessageItemBase-) | Обновляет сообщение в папке. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FolderInfo() {#FolderInfo--}
```
public FolderInfo()
```


Инициализирует новый экземпляр класса [FolderInfo](../../com.aspose.email/folderinfo).

### ItemMoved {#ItemMoved}
```
public Event<ItemMovedEventHandler> ItemMoved
```


Происходит, когда элемент перемещается в другую папку.

### MessageAdded {#MessageAdded}
```
public final Event<MessageAddedEventHandler> MessageAdded
```


Происходит, когда сообщение добавляется в текущую папку.

### addFile(String fileName, String messageClass) {#addFile-java.lang.String-java.lang.String-}
```
public final String addFile(String fileName, String messageClass)
```


Добавляет файл в папку pst.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла, необходимого для добавления. |
| messageClass | java.lang.String | Класс сообщения. |

**Returns:**
java.lang.String - Строка, представляющая EntryId добавленного сообщения.
### addMapiMessageItem(IMapiMessageItem item) {#addMapiMessageItem-com.aspose.email.IMapiMessageItem-}
```
public final String addMapiMessageItem(IMapiMessageItem item)
```


Добавляет объект IMapiMessageItem в папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| item | [IMapiMessageItem](../../com.aspose.email/imapimessageitem) | Элемент, необходимый для добавления. |

**Returns:**
java.lang.String - Строка, представляющая EntryId добавленного элемента.
### addMessage(MapiMessage message) {#addMessage-com.aspose.email.MapiMessage-}
```
public final String addMessage(MapiMessage message)
```


Добавляет новое сообщение в папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | Сообщение, необходимое для добавления. |

**Returns:**
java.lang.String - Строка, представляющая EntryId добавленного сообщения.
### addMessages(Iterable<MapiMessage> messages) {#addMessages-java.lang.Iterable-com.aspose.email.MapiMessage--}
```
public final void addMessages(Iterable<MapiMessage> messages)
```


Обеспечивает добавление сообщений в пакетном режиме.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messages | java.lang.Iterable<com.aspose.email.MapiMessage> | Экземпляр IEnumerator, представляющий перечислитель, который поддерживает итерацию по коллекции [MapiMessage](../../com.aspose.email/mapimessage). |

### addSubFolder(String name) {#addSubFolder-java.lang.String-}
```
public final FolderInfo addSubFolder(String name)
```


Добавляет новую подпапку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя подпапки. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The new sub-folder.
### addSubFolder(String name, boolean createHierarchy) {#addSubFolder-java.lang.String-boolean-}
```
public final FolderInfo addSubFolder(String name, boolean createHierarchy)
```


Добавляет новую подпапку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя подпапки. |
| createHierarchy | boolean | Если установить в  true , можно создать иерархию папок, используя строковую нотацию. Обратный слеш ('\\') используется в качестве разделителя пути. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The new sub-folder.
### addSubFolder(String name, FolderCreationOptions creationOptions) {#addSubFolder-java.lang.String-com.aspose.email.FolderCreationOptions-}
```
public final FolderInfo addSubFolder(String name, FolderCreationOptions creationOptions)
```


Добавляет подпапку с указанным именем в текущую папку, используя предоставленные параметры создания.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя подпапки для добавления. |
|  | creationOptions | [FolderCreationOptions](../../com.aspose.email/foldercreationoptions) | Параметры создания подпапки. |

--------------------

Параметр name указывает имя подпапки для добавления. Параметр creationOptions позволяет настроить поведение создания подпапки, например указать, следует ли создавать иерархию родительских папок и класс контейнера новой подпапки. Если подпапка с указанным именем уже существует, поведение зависит от значения FolderCreationOptions.AllowNameCaseDifference ([FolderCreationOptions.getAllowNameCaseDifference](../../com.aspose.email/foldercreationoptions\#getAllowNameCaseDifference)/[FolderCreationOptions.setAllowNameCaseDifference(boolean)](../../com.aspose.email/foldercreationoptions\#setAllowNameCaseDifference-boolean-)). Если FolderCreationOptions.AllowNameCaseDifference ([FolderCreationOptions.getAllowNameCaseDifference](../../com.aspose.email/foldercreationoptions\#getAllowNameCaseDifference)/[FolderCreationOptions.setAllowNameCaseDifference(boolean)](../../com.aspose.email/foldercreationoptions\#setAllowNameCaseDifference-boolean-)) установлено в true, различие в регистре имени будет разрешено, и подпапка будет добавлена, даже если существует папка с тем же именем, но в другом регистре. Если FolderCreationOptions.AllowNameCaseDifference ([FolderCreationOptions.getAllowNameCaseDifference](../../com.aspose.email/foldercreationoptions\#getAllowNameCaseDifference)/[FolderCreationOptions.setAllowNameCaseDifference(boolean)](../../com.aspose.email/foldercreationoptions\#setAllowNameCaseDifference-boolean-)) установлено в false, сравнение будет регистронезависимым, и будет выброшено InvalidOperationException, указывающее, что папка с указанным именем уже существует. Имя может содержать обратный слеш (\\\\) в качестве разделителей пути (например, \"parent1\\\\parent2\\\\subfolder\"). В этом случае, если FolderCreationOptions.CreateHierarchy ([FolderCreationOptions.getCreateHierarchy](../../com.aspose.email/foldercreationoptions\#getCreateHierarchy)/[FolderCreationOptions.setCreateHierarchy(boolean)](../../com.aspose.email/foldercreationoptions\#setCreateHierarchy-boolean-)) установлено в true, должна быть создана иерархия родительских папок. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The [FolderInfo](../../com.aspose.email/folderinfo) representing the added subfolder.
### addSubFolder(String name, String containerClass) {#addSubFolder-java.lang.String-java.lang.String-}
```
public final FolderInfo addSubFolder(String name, String containerClass)
```


Добавляет новую подпапку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя подпапки. |
| containerClass | java.lang.String | Класс контейнера объекта подпапки. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The new subfolder.
### changeContainerClass(String containerClass) {#changeContainerClass-java.lang.String-}
```
public final void changeContainerClass(String containerClass)
```


Изменяет класс контейнера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| containerClass | java.lang.String | Класс контейнера объекта папки. |

### changeDisplayName(String newName) {#changeDisplayName-java.lang.String-}
```
public final void changeDisplayName(String newName)
```


Изменяет отображаемое имя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newName | java.lang.String | Новое имя. |

### changeMessages(MapiPropertyCollection updatedProperties) {#changeMessages-com.aspose.email.MapiPropertyCollection-}
```
public final void changeMessages(MapiPropertyCollection updatedProperties)
```


Изменяет все сообщения в папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| updatedProperties | [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection) | Обновленные свойства. |

### changeMessages(Iterable<String> entryIdCollection, MapiPropertyCollection updatedProperties) {#changeMessages-java.lang.Iterable-java.lang.String--com.aspose.email.MapiPropertyCollection-}
```
public final void changeMessages(Iterable<String> entryIdCollection, MapiPropertyCollection updatedProperties)
```


Изменяет сообщения в папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdCollection | java.lang.Iterable<java.lang.String> | Коллекция идентификаторов записей. |
| updatedProperties | [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection) | Обновленные свойства. |

### deleteChildItem(byte[] entryId) {#deleteChildItem-byte---}
```
public final void deleteChildItem(byte[] entryId)
```


Удаляет элемент (папку или сообщение) по его entryId.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | entryId | byte[] | Идентификатор записи. |

--------------------

Элемент должен находиться в папке. |

### deleteChildItems(Iterable<String> entryIdCollection) {#deleteChildItems-java.lang.Iterable-java.lang.String--}
```
public final void deleteChildItems(Iterable<String> entryIdCollection)
```


Удаляет дочерние сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryIdCollection | java.lang.Iterable<java.lang.String> | Коллекция идентификаторов записей. |

### enumerateFolders() {#enumerateFolders--}
```
public final System.Collections.Generic.IGenericEnumerable<FolderInfo> enumerateFolders()
```


Предоставляет перечислитель, который поддерживает итерацию подпапок в папке.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.FolderInfo> -  System.Collections.Generic.IEnumerableltTgt , который представляет перечислитель, проходящий по подпапкам в папке.
### enumerateFolders(int kind) {#enumerateFolders-int-}
```
public final System.Collections.Generic.IGenericEnumerable<FolderInfo> enumerateFolders(int kind)
```


Предоставляет перечислитель, который поддерживает итерацию подпапок в папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| kind | int | Тип [FolderKind](../../com.aspose.email/folderkind), который представляет тип папки. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.FolderInfo> -  System.Collections.Generic.IEnumerableltTgt , который представляет перечислитель, проходящий по подпапкам в папке.
### enumerateMapiMessages() {#enumerateMapiMessages--}
```
public final System.Collections.Generic.IGenericEnumerable<MapiMessage> enumerateMapiMessages()
```


Предоставляет перечислитель, поддерживающий перебор сообщений в папке.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MapiMessage> -  System.Collections.Generic.IEnumerableltTgt , который представляет перечислитель, проходящий по сообщениям в папке.
### enumerateMessageObjects() {#enumerateMessageObjects--}
```
public final System.Collections.Generic.IGenericEnumerable<MessageObject> enumerateMessageObjects()
```


Предоставляет перечислитель, поддерживающий перебор сообщений в папке.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageObject> -  System.Collections.Generic.IEnumerableltTgt , который представляет перечислитель, проходящий по сообщениям в папке.
### enumerateMessages() {#enumerateMessages--}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages()
```


Получает объекты [MessageInfo](../../com.aspose.email/messageinfo) из папки.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> - Перечисляемая коллекция всех объектов [MessageInfo](../../com.aspose.email/messageinfo) в папке, исключая элементы, связанные с информацией о папке (FAI).

--------------------

Используйте этот метод для перебора всех сообщений в папке без применения каких-либо фильтров или ограничений. Элементы, связанные с информацией о папке (FAI), такие как скрытые метаданные или элементы конфигурации, не включаются в возвращаемую коллекцию.
### enumerateMessages(MailQuery mailQuery) {#enumerateMessages-com.aspose.email.MailQuery-}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages(MailQuery mailQuery)
```


Получает коллекцию объектов [MessageInfo](../../com.aspose.email/messageinfo), соответствующих указанному запросу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | mailQuery | [MailQuery](../../com.aspose.email/mailquery) | Критерии запроса, используемые для фильтрации сообщений. |

--------------------

Используйте этот метод для получения сообщений, удовлетворяющих определённым условиям, таким как отправитель, тема или диапазон дат, как определено в mailQuery . |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> - Перечисляемая коллекция объектов [MessageInfo](../../com.aspose.email/messageinfo), соответствующих запросу.
### enumerateMessages(int kind) {#enumerateMessages-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages(int kind)
```


Получает коллекцию объектов [MessageInfo](../../com.aspose.email/messageinfo) указанного типа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | вид | int | Тип элементов для получения, например обычные сообщения или элементы, связанные с информацией о папке. |

--------------------

Используйте этот метод для фильтрации элементов по их типу, например для различения сообщений и элементов, связанных с информацией о папке. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> - Перечисляемая коллекция объектов [MessageInfo](../../com.aspose.email/messageinfo) указанного типа.
### enumerateMessages(int startIndex, int count) {#enumerateMessages-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages(int startIndex, int count)
```


Получает коллекцию объектов [MessageInfo](../../com.aspose.email/messageinfo), начиная с определённого индекса и ограниченную указанным количеством.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | int | Нулевой индекс первого сообщения для получения. |
|  | count | int | Максимальное количество сообщений для получения. Если установлено значение -1, возвращаются все сообщения, начиная с указанного startIndex . |

--------------------

Используйте этот метод для получения подмножества сообщений из папки, что полезно при постраничном получении или в сценариях, требующих контролируемой обработки сообщений. Когда count установлено в -1, возвращаются все сообщения от startIndex до конца папки. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> - Перечисляемая коллекция объектов [MessageInfo](../../com.aspose.email/messageinfo), начинающаяся с указанного индекса.
### enumerateMessagesEntryId() {#enumerateMessagesEntryId--}
```
public final System.Collections.Generic.IGenericEnumerable<String> enumerateMessagesEntryId()
```


Перечисляет entryID сообщений.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> -  System.Collections.Generic.IEnumerableltTgt , который представляет перечислитель, проходящий по entryID сообщений в папке.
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
### getContainerClass() {#getContainerClass--}
```
public final String getContainerClass()
```


Получает класс контейнера объекта папки.

Значение: контейнерный класс.

**Returns:**
java.lang.String
### getContentCount() {#getContentCount--}
```
public final int getContentCount()
```


Получает общее количество элементов в папке.

Значение: количество элементов.

**Returns:**
int
### getContentUnreadCount() {#getContentUnreadCount--}
```
public final int getContentUnreadCount()
```


Получает количество непрочитанных элементов в папке.

Значение: количество непрочитанных элементов.

**Returns:**
int
### getContents() {#getContents--}
```
public final MessageInfoCollection getContents()
```


Получить коллекцию сообщений.
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo) такой как тема, отправитель, получатели. С точки зрения производительности это наиболее подходящий вариант для получения основной информации о сообщениях. Для извлечения полных данных сообщения предоставлен метод [PersonalStorage.extractMessage(MessageInfo)](../../com.aspose.email/personalstorage\#extractMessage-MessageInfo-).

**Returns:**
[MessageInfoCollection](../../com.aspose.email/messageinfocollection) - Collection of MessageInfo.
### getContents(boolean tryToReadCorruptedContents) {#getContents-boolean-}
```
public final MessageInfoCollection getContents(boolean tryToReadCorruptedContents)
```


Получить коллекцию сообщений.
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo) такой как тема, отправитель, получатели. С точки зрения производительности это наиболее подходящий вариант для получения основной информации о сообщениях. Для извлечения полных данных сообщения предоставлен метод [PersonalStorage.extractMessage(MessageInfo)](../../com.aspose.email/personalstorage\#extractMessage-MessageInfo-).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tryToReadCorruptedContents | boolean | Если значение этого параметра равно true, метод попытается прочитать содержимое, даже если файл повреждён. Это значение можно использовать, если метод GetContents() бросает исключение о повреждении файла. Если значение этого параметра равно false, метод работает так же, как метод GetContents() без параметров. |

**Returns:**
[MessageInfoCollection](../../com.aspose.email/messageinfocollection) - Collection of MessageInfo.
### getContents(MailQuery query) {#getContents-com.aspose.email.MailQuery-}
```
public final MessageInfoCollection getContents(MailQuery query)
```


Получить коллекцию сообщений.
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo) такой как тема, отправитель, получатели. С точки зрения производительности это наиболее подходящий вариант для получения основной информации о сообщениях. Для извлечения полных данных сообщения предоставлен метод [PersonalStorage.extractMessage(MessageInfo)](../../com.aspose.email/personalstorage\#extractMessage-MessageInfo-).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) которая представляет запрос поиска. |

**Returns:**
[MessageInfoCollection](../../com.aspose.email/messageinfocollection) - Collection of MessageInfo.
### getContents(MailQuery query, int startIndex, int count) {#getContents-com.aspose.email.MailQuery-int-int-}
```
public final MessageInfoCollection getContents(MailQuery query, int startIndex, int count)
```


Получить коллекцию сообщений.
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo) такой как тема, отправитель, получатели. С точки зрения производительности это наиболее подходящий вариант для получения основной информации о сообщениях. Для извлечения полных данных сообщения предоставлен метод [PersonalStorage.extractMessage(MessageInfo)](../../com.aspose.email/personalstorage\#extractMessage-MessageInfo-).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) которая представляет запрос поиска. |
| startIndex | int | Индекс начального сообщения. |
| count | int | Количество сообщений, которые будут получены. |

**Returns:**
[MessageInfoCollection](../../com.aspose.email/messageinfocollection) - Collection of MessageInfo.
### getContents(int kind) {#getContents-int-}
```
public final MessageInfoCollection getContents(int kind)
```


Получить коллекцию сообщений.
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo) такой как тема, отправитель, получатели. С точки зрения производительности это наиболее подходящий вариант для получения основной информации о сообщениях. Для извлечения полных данных сообщения предоставлен метод [PersonalStorage.extractMessage(MessageInfo)](../../com.aspose.email/personalstorage\#extractMessage-MessageInfo-).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| вид | int | Тип сообщения. |

**Returns:**
[MessageInfoCollection](../../com.aspose.email/messageinfocollection) - Collection of MessageInfo.
### getContents(int startIndex, int count) {#getContents-int-int-}
```
public final MessageInfoCollection getContents(int startIndex, int count)
```


Получает коллекцию сообщений.
Метод используется для отображения краткой информации о сообщении [MessageInfo](../../com.aspose.email/messageinfo) такой как тема, отправитель, получатели. С точки зрения производительности это наиболее подходящий вариант для получения основной информации о сообщениях. Для извлечения полных данных сообщения предоставлен метод [PersonalStorage.extractMessage(MessageInfo)](../../com.aspose.email/personalstorage\#extractMessage-MessageInfo-).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | int | Индекс начального сообщения. |
|  | count | int | Количество сообщений, которые будут получены. |

--------------------

Если параметр "count" меньше 0 или больше оставшегося количества сообщений, будет возвращено оставшееся количество сообщений. |

**Returns:**
[MessageInfoCollection](../../com.aspose.email/messageinfocollection) - Collection of MessageInfo.
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


Получает отображаемое имя папки.

Значение: Отображаемое имя.

**Returns:**
java.lang.String
### getEntryId() {#getEntryId--}
```
public final byte[] getEntryId()
```


Получает идентификатор записи.

Значение: идентификатор записи.

**Returns:**
byte[]
### getEntryIdString() {#getEntryIdString--}
```
public final String getEntryIdString()
```


Получает строковое представление идентификатора записи.

Значение: строка идентификатора записи.

**Returns:**
java.lang.String
### getLastModificationTime() {#getLastModificationTime--}
```
public final Date getLastModificationTime()
```


Получает время последнего изменения.

Значение: время последнего изменения. Если у папки нет свойства PR\_LAST\_MODIFICATION\_TIME, возвращается DateTime.MinValue.

**Returns:**
java.util.Date
### getPredefinedType(boolean getForTopLevelParent) {#getPredefinedType-boolean-}
```
public final int getPredefinedType(boolean getForTopLevelParent)
```


Получает тип предопределённой папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | getForTopLevelParent | boolean | Если true, возвращает предопределённый тип для родительской папки верхнего уровня. Это определяет, является ли текущая папка подпапкой предопределённой папки. Если false, возвращает предопределённый тип для текущей папки. |

--------------------

Проверяет, предопределена ли папка, возвращая соответствующий тип. |

**Returns:**
int — значение перечисления [StandardIpmFolder](../../com.aspose.email/standardipmfolder). Если папка не предопределена, возвращается [StandardIpmFolder.Unspecified](../../com.aspose.email/standardipmfolder\#Unspecified).
### getProperties() {#getProperties--}
```
public final MapiPropertyCollection getProperties()
```


Получает свойства папки.

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getSubFolder(String name) {#getSubFolder-java.lang.String-}
```
public final FolderInfo getSubFolder(String name)
```


Получить подпапку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя подпапки. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A FolderInfo object.
### getSubFolder(String name, boolean ignoreCase) {#getSubFolder-java.lang.String-boolean-}
```
public final FolderInfo getSubFolder(String name, boolean ignoreCase)
```


Получает подпапку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя подпапки. |
| ignoreCase | boolean | Указывает, что поиск должен игнорировать регистр при сопоставлении имени папки. |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A FolderInfo object.
### getSubFolder(String name, boolean ignoreCase, boolean handlePathSeparator) {#getSubFolder-java.lang.String-boolean-boolean-}
```
public final FolderInfo getSubFolder(String name, boolean ignoreCase, boolean handlePathSeparator)
```


Получает подпапку с указанным именем из текущей папки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя подпапки для получения. |
| ignoreCase | boolean | Указывает, следует ли выполнять поиск папок с заданным именем без учёта регистра. |
|  | handlePathSeparator | boolean | Указывает, следует ли рассматривать указанное имя папки как путь, если оно содержит обратные слеши. |

--------------------

Параметр  name  указывает имя подпапки для получения. Параметр  ignoreCase  определяет, должен ли поиск имени подпапки быть чувствительным к регистру или нет. Если установлен в  true , поиск будет без учёта регистра, иначе — с учётом регистра. Параметр  handlePathSeparator  указывает, следует ли рассматривать указанное имя папки как путь, если оно содержит обратные слеши. Если установлен в  true , метод будет интерпретировать имя папки как путь, пытаясь перейти к подпапке по этому пути. Если установлен в  false , метод будет рассматривать имя папки как простое имя, ищя подпапку с точным совпадением имени. Если подпапка найдена, метод возвращает объект [FolderInfo](../../com.aspose.email/folderinfo) представляющий найденную подпапку. Если подпапка не найдена, метод возвращает  null . |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The [FolderInfo](../../com.aspose.email/folderinfo) representing the retrieved subfolder, or  null  if the subfolder is not found.
### getSubFolders() {#getSubFolders--}
```
public final FolderInfoCollection getSubFolders()
```


Получает коллекцию подпапок.

**Returns:**
[FolderInfoCollection](../../com.aspose.email/folderinfocollection) - The FolderInfo collection.
### getSubFolders(MailQuery query) {#getSubFolders-com.aspose.email.MailQuery-}
```
public final FolderInfoCollection getSubFolders(MailQuery query)
```


Получает коллекцию подпапок.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) которая представляет запрос поиска. |

**Returns:**
[FolderInfoCollection](../../com.aspose.email/folderinfocollection) - The FolderInfo collection.
### getSubFolders(int kind) {#getSubFolders-int-}
```
public final FolderInfoCollection getSubFolders(int kind)
```


Получает коллекцию подпапок.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| kind | int | Тип [FolderKind](../../com.aspose.email/folderkind), который представляет тип папки. |

**Returns:**
[FolderInfoCollection](../../com.aspose.email/folderinfocollection) - The FolderInfo collection.
### hasSubFolders() {#hasSubFolders--}
```
public final boolean hasSubFolders()
```


Получает значение, указывающее, имеет ли объект Folder какие-либо подпапки.

Значение: У него есть подпапки.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### mergeWith(FolderInfo sourceFolder) {#mergeWith-com.aspose.email.FolderInfo-}
```
public final void mergeWith(FolderInfo sourceFolder)
```


Объединяет папку с папкой из другого PST.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolder | [FolderInfo](../../com.aspose.email/folderinfo) | Исходная папка. |

### mergeWith(FolderInfo sourceFolder, boolean recursiveHandler) {#mergeWith-com.aspose.email.FolderInfo-boolean-}
```
public final void mergeWith(FolderInfo sourceFolder, boolean recursiveHandler)
```


Объединяет папку с папкой из другого pst. Событие OnItemMoved вызывается как для сообщений, так и для каталогов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFolder | [FolderInfo](../../com.aspose.email/folderinfo) | Исходная папка. |
| recursiveHandler | boolean | Если true, OnItemMoved будет вызвано для всех сообщений, включая сообщения в подпапках, иначе OnItemMoved будет вызвано только для сообщений в текущей папке. |

### moveContents(FolderInfo newFolder) {#moveContents-com.aspose.email.FolderInfo-}
```
public final void moveContents(FolderInfo newFolder)
```


Перемещает содержимое в новую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newFolder | [FolderInfo](../../com.aspose.email/folderinfo) | Новая папка. |

### moveSubfolders(FolderInfo newFolder) {#moveSubfolders-com.aspose.email.FolderInfo-}
```
public final void moveSubfolders(FolderInfo newFolder)
```


Перемещает подпапки в новую родительскую папку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| newFolder | [FolderInfo](../../com.aspose.email/folderinfo) | Новая родительская папка. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### retrieveFullPath() {#retrieveFullPath--}
```
public final String retrieveFullPath()
```


Получает полный путь к папке внутри PST‑файла.

**Returns:**
java.lang.String — строка, представляющая полный путь.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### updateMessage(String entryId, MapiMessageItemBase updatedMessage) {#updateMessage-java.lang.String-com.aspose.email.MapiMessageItemBase-}
```
public final void updateMessage(String entryId, MapiMessageItemBase updatedMessage)
```


Обновляет сообщение в папке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Идентификатор записи сообщения. |
| updatedMessage | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Обновленное сообщение. |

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

