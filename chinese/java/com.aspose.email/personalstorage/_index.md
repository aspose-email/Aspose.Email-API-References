---
title: "PersonalStorage"
second_title: "Aspose.Email for Java API 参考"
description: "提供访问和操作 Microsoft Outlook 使用的 PST Personal Storage Table 文件的功能。"
type: docs
weight: 585
url: /zh/java/com.aspose.email/personalstorage/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class PersonalStorage implements System.IDisposable, Closeable
```

提供访问和操作 Microsoft Outlook 使用的 PST（个人存储表）文件的功能。

PersonalStorage 类封装了用于创建、打开和处理 PST 文件内容的方法，包括电子邮件、约会、联系人、任务以及其他个人信息。

示例：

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
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PersonalStorage(TraversalExceptionsCallback callback)](#PersonalStorage-com.aspose.email.TraversalExceptionsCallback-) | 初始化 [PersonalStorage](../../com.aspose.email/personalstorage) 类的新实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [ItemMoved](#ItemMoved) | 当项目移动到另一个文件夹时发生。 |
| [StorageProcessed](#StorageProcessed) | 在拆分和合并操作中，当创建新的 pst 块或处理下一个文件并需要合并时发生。 |
| [StorageProcessing](#StorageProcessing) | 在处理存储之前发生。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [canWrite()](#canWrite--) | 获取一个值，指示当前 pst 是否支持写入。 |
| [changeMessage(String entryId, MapiPropertyCollection updatedProperties)](#changeMessage-java.lang.String-com.aspose.email.MapiPropertyCollection-) | 更改消息属性。 |
| [close()](#close--) |  |
| [convertTo(int format)](#convertTo-int-) | 将当前对象转换为指定格式。 |
| [create(System.IO.Stream stream, int version)](#create-com.aspose.ms.System.IO.Stream-int-) | 在流中创建 PST。 |
| [create(System.IO.Stream stream, int version, boolean leaveStreamOpen)](#create-com.aspose.ms.System.IO.Stream-int-boolean-) | 在流中创建 PST。 |
| [create(OutputStream stream, int version)](#create-java.io.OutputStream-int-) | 在流中创建 PST。 |
| [create(OutputStream stream, int version, boolean leaveStreamOpen)](#create-java.io.OutputStream-int-boolean-) | 在流中创建 PST。 |
| [create(OutputStream stream, int blockSize, int version)](#create-java.io.OutputStream-int-int-) | 在流中创建 PST。 |
| [create(String fileName, int version)](#create-java.lang.String-int-) | 使用指定的文件名创建新的 PST 文件。 |
| [create(SeekableByteChannel channel, int version)](#create-java.nio.channels.SeekableByteChannel-int-) | 在 java.nio.channels 中创建 PST。 |
| [createPredefinedFolder(String name, int defaultFolder)](#createPredefinedFolder-java.lang.String-int-) | 创建标准的个人间消息 (IPM) 文件夹。 |
| [createPredefinedFolder(String name, int defaultFolder, boolean createHierarchy)](#createPredefinedFolder-java.lang.String-int-boolean-) | 创建标准的个人间消息 (IPM) 文件夹。 |
| [deleteItem(String entryId)](#deleteItem-java.lang.String-) | 根据其 entryId 删除项目（文件夹或消息） |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [enumerateMessages(String entryId)](#enumerateMessages-java.lang.String-) | 公开枚举器，支持对文件夹中消息的迭代。 |
| [enumerateMessages(String entryId, int startIndex, int count)](#enumerateMessages-java.lang.String-int-int-) | 公开枚举器，支持对文件夹中消息的迭代。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [extractAttachments(MessageInfo messageInfo)](#extractAttachments-com.aspose.email.MessageInfo-) | 提取附件。 |
| [extractAttachments(String entryId)](#extractAttachments-java.lang.String-) | 提取附件。 |
| [extractMessage(byte[] entryId)](#extractMessage-byte---) | 从 PST 获取消息。 |
| [extractMessage(MessageInfo messageInfo)](#extractMessage-com.aspose.email.MessageInfo-) | 从 PST 获取消息。 |
| [extractMessage(String entryId)](#extractMessage-java.lang.String-) | 从 PST 获取消息。 |
| [extractProperty(byte[] entryId, long tag)](#extractProperty-byte---long-) | 获取项目的指定属性，而无需完整提取项目。 |
| [extractRecipients(MessageInfo messageInfo)](#extractRecipients-com.aspose.email.MessageInfo-) | 提取收件人。 |
| [extractRecipients(String entryId)](#extractRecipients-java.lang.String-) | 提取收件人。 |
| [findAndExtractSoftDeletedItems()](#findAndExtractSoftDeletedItems--) | 查找并提取 PST 中软删除的消息。 |
| [findMessages(String parentEntryId)](#findMessages-java.lang.String-) | 查找当前文件夹中消息的标识符。 |
| [findSubfolders(String parentEntryId)](#findSubfolders-java.lang.String-) | 查找当前文件夹中子文件夹的标识符。 |
| [fromFile(String fileName)](#fromFile-java.lang.String-) | 从文件加载 PST。 |
| [fromFile(String fileName, boolean writable)](#fromFile-java.lang.String-boolean-) | 从文件加载 PST。 |
| [fromFile(String fileName, PersonalStorageLoadOptions loadOptions)](#fromFile-java.lang.String-com.aspose.email.PersonalStorageLoadOptions-) | 从文件加载 PST。 |
| [fromStream(System.IO.Stream stream)](#fromStream-com.aspose.ms.System.IO.Stream-) | 从流加载 PST。 |
| [fromStream(System.IO.Stream stream, boolean writable)](#fromStream-com.aspose.ms.System.IO.Stream-boolean-) | 从流加载 PST。 |
| [fromStream(System.IO.Stream stream, PersonalStorageLoadOptions loadOptions)](#fromStream-com.aspose.ms.System.IO.Stream-com.aspose.email.PersonalStorageLoadOptions-) | 从流加载 PST。 |
| [fromStream(InputStream stream)](#fromStream-java.io.InputStream-) | 从流加载 PST。 |
| [fromStream(InputStream stream, boolean writable)](#fromStream-java.io.InputStream-boolean-) | 从流加载 PST。 |
| [fromStream(InputStream stream, PersonalStorageLoadOptions loadOptions)](#fromStream-java.io.InputStream-com.aspose.email.PersonalStorageLoadOptions-) | 从流加载 PST。 |
| [getCategories()](#getCategories--) | 检索 PST 项目类别列表，每个类别包含名称和关联颜色。 |
| [getClass()](#getClass--) |  |
| [getFolderById(byte[] entryId)](#getFolderById-byte---) | 从 PST 获取个人文件夹。 |
| [getFolderById(String entryIdString)](#getFolderById-java.lang.String-) | 从 PST 获取个人文件夹。 |
| [getFormat()](#getFormat--) | 获取文件格式。 |
| [getParentFolder(byte[] entryId)](#getParentFolder-byte---) | 获取消息的父文件夹。 |
| [getParentFolder(String entryIdString)](#getParentFolder-java.lang.String-) | 获取消息的父文件夹。 |
| [getPredefinedFolder(int defaultFolder)](#getPredefinedFolder-int-) | 从 PST 获取标准的个人间消息 (IPM) 文件夹。 |
| [getRootFolder()](#getRootFolder--) | 获取 PST 的根文件夹。 |
| [getStore()](#getStore--) | 获取 PST 消息存储。 |
| [hashCode()](#hashCode--) |  |
| [isUnicode()](#isUnicode--) | 获取一个值，指示 PST 文件格式是否为 Unicode。 |
| [load(System.IO.Stream stream)](#load-com.aspose.ms.System.IO.Stream-) | 从流加载 PST。 |
| [load(InputStream stream)](#load-java.io.InputStream-) | 从流加载 PST。 |
| [load(String fileName)](#load-java.lang.String-) | 从文件加载 PST。 |
| [mergeWith(InputStream[] sourceStreams)](#mergeWith-java.io.InputStream---) | 将 pst 存储与一个或多个其他 pst 流合并。 |
| [mergeWith(String[] sourceFileNames)](#mergeWith-java.lang.String---) | 将 pst 存储与一个或多个其他 pst 文件合并。 |
| [moveItem(FolderInfo folder, FolderInfo newFolder)](#moveItem-com.aspose.email.FolderInfo-com.aspose.email.FolderInfo-) | 将指定文件夹移动到当前 pst 中的新父文件夹。 |
| [moveItem(MessageInfo message, FolderInfo newFolder)](#moveItem-com.aspose.email.MessageInfo-com.aspose.email.FolderInfo-) | 将指定消息移动到当前 pst 中的新文件夹。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [saveAs(OutputStream stream, int format)](#saveAs-java.io.OutputStream-int-) | 将当前对象以指定的文件格式保存到流中。 |
| [saveAs(String fileName, int format)](#saveAs-java.lang.String-int-) | 将当前对象以指定的文件格式保存到另一个文件中。 |
| [saveMessageToFile(String entryId, String fileName)](#saveMessageToFile-java.lang.String-java.lang.String-) | saveMessageToFile. |
| [saveMessageToStream(String entryId, OutputStream stream)](#saveMessageToStream-java.lang.String-java.io.OutputStream-) | 将消息（使用指定的 entryID）保存到流中。 |
| [splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String path)](#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-) | 根据条件拆分 pst 存储。 |
| [splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String partFileNamePrefix, String path)](#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-java.lang.String-) | 根据条件拆分 pst 存储。 |
| [splitInto(long chunkSize, String path)](#splitInto-long-java.lang.String-) | 将 pst 存储拆分为更小的部分。 |
| [splitInto(long chunkSize, String partFileNamePrefix, String path)](#splitInto-long-java.lang.String-java.lang.String-) | 将 pst 存储拆分为更小的部分。 |
| [toString()](#toString--) |  |
| [tryToGetFolderById(String entryIdString, FolderInfo[] folder)](#tryToGetFolderById-java.lang.String-com.aspose.email.FolderInfo---) | 获取与指定 entry ID 关联的文件夹。 |
| [tryToSaveMessage(String entryId, OutputStream stream)](#tryToSaveMessage-java.lang.String-java.io.OutputStream-) | 将消息（使用指定的 entryID）保存到流中。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PersonalStorage(TraversalExceptionsCallback callback) {#PersonalStorage-com.aspose.email.TraversalExceptionsCallback-}
```
public PersonalStorage(TraversalExceptionsCallback callback)
```


初始化 [PersonalStorage](../../com.aspose.email/personalstorage) 类的新实例。允许设置回调方法以处理 PST 遍历期间发生的异常。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | [TraversalExceptionsCallback](../../com.aspose.email/traversalexceptionscallback) | 异常回调。 |

### ItemMoved {#ItemMoved}
```
public final Event<ItemMovedEventHandler> ItemMoved
```


当项目移动到另一个文件夹时发生。

### StorageProcessed {#StorageProcessed}
```
public final Event<StorageProcessedEventHandler> StorageProcessed
```


在拆分和合并操作中，当创建新的 pst 块或处理下一个文件并需要合并时发生。

### StorageProcessing {#StorageProcessing}
```
public final Event<StorageProcessingEventHandler> StorageProcessing
```


在存储被处理之前发生。该事件在合并或拆分操作中处理下一个存储之前触发。

### canWrite() {#canWrite--}
```
public final boolean canWrite()
```


获取一个值，指示当前 pst 是否支持写入。

**Returns:**
boolean
### changeMessage(String entryId, MapiPropertyCollection updatedProperties) {#changeMessage-java.lang.String-com.aspose.email.MapiPropertyCollection-}
```
public final void changeMessage(String entryId, MapiPropertyCollection updatedProperties)
```


更改消息属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 消息的 entry 标识符。 |
| updatedProperties | [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection) | 已更新的属性。 |

### close() {#close--}
```
public void close()
```




### convertTo(int format) {#convertTo-int-}
```
public final void convertTo(int format)
```


将当前对象转换为指定格式。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | format | int | 要将当前对象转换为的 FileFormat。 |

--------------------

它用于快速的 OST 到 PST 转换。该方法不支持由 MS Office 2013 及更高版本创建的 OST 的转换。要转换更高版本的 OST，请创建一个新 PST 并使用 \#mergeWith(Stream[]).mergeWith(Stream[]) 方法。 |

### create(System.IO.Stream stream, int version) {#create-com.aspose.ms.System.IO.Stream-int-}
```
public static PersonalStorage create(System.IO.Stream stream, int version)
```


在流中创建 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | 创建 PST 的流。 |
|  | version | int | PST 文件版本。 |

--------------------

注意，目前仅支持创建 Unicode 文件版本。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(System.IO.Stream stream, int version, boolean leaveStreamOpen) {#create-com.aspose.ms.System.IO.Stream-int-boolean-}
```
public static PersonalStorage create(System.IO.Stream stream, int version, boolean leaveStreamOpen)
```


在流中创建 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | 创建 PST 的流。 |
| version | int | PST 文件版本。 |
|  | leaveStreamOpen | boolean | 当释放 PersonalStorage 时保持流打开。 |

--------------------

注意，目前仅支持创建 Unicode 文件版本。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(OutputStream stream, int version) {#create-java.io.OutputStream-int-}
```
public static PersonalStorage create(OutputStream stream, int version)
```


在流中创建 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 创建 PST 的流。 |
|  | version | int | PST 文件版本。 |

--------------------

注意，目前仅支持创建 Unicode 文件版本。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(OutputStream stream, int version, boolean leaveStreamOpen) {#create-java.io.OutputStream-int-boolean-}
```
public static PersonalStorage create(OutputStream stream, int version, boolean leaveStreamOpen)
```


在流中创建 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 创建 PST 的流。 |
| version | int | PST 文件版本。 |
|  | leaveStreamOpen | boolean | 当释放 PersonalStorage 时保持流打开。 |

--------------------

注意，目前仅支持创建 Unicode 文件版本。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(OutputStream stream, int blockSize, int version) {#create-java.io.OutputStream-int-int-}
```
public static PersonalStorage create(OutputStream stream, int blockSize, int version)
```


在流中创建 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 创建 PST 的流。 |
| blockSize | int | 用于扩展缓存缓冲区的最佳块大小（单位：字节）。 |
|  | version | int | PST 文件版本。 |

--------------------

注意，目前仅支持创建 Unicode 文件版本。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(String fileName, int version) {#create-java.lang.String-int-}
```
public static PersonalStorage create(String fileName, int version)
```


使用指定的文件名创建新的 PST 文件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | 文件的完整名称。 |
|  | version | int | PST 文件版本。 |

--------------------

注意，目前仅支持创建 Unicode 文件版本。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### create(SeekableByteChannel channel, int version) {#create-java.nio.channels.SeekableByteChannel-int-}
```
public static PersonalStorage create(SeekableByteChannel channel, int version)
```


在 java.nio.channels 中创建 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| channel | java.nio.channels.SeekableByteChannel | 创建 PST 的 java.nio.channel。 |
|  | version | int | PST 文件版本。 |

--------------------

注意，目前仅支持创建 Unicode 文件版本。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the new PST.
### createPredefinedFolder(String name, int defaultFolder) {#createPredefinedFolder-java.lang.String-int-}
```
public final FolderInfo createPredefinedFolder(String name, int defaultFolder)
```


创建标准的个人间消息 (IPM) 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 文件夹的名称。 |
| defaultFolder | int | 枚举 [StandardIpmFolder](../../com.aspose.email/standardipmfolder) 的值。 |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A [FolderInfo](../../com.aspose.email/folderinfo) object that represents a standard IPM folder.
### createPredefinedFolder(String name, int defaultFolder, boolean createHierarchy) {#createPredefinedFolder-java.lang.String-int-boolean-}
```
public final FolderInfo createPredefinedFolder(String name, int defaultFolder, boolean createHierarchy)
```


创建标准的个人间消息 (IPM) 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 文件夹的名称。 |
| defaultFolder | int | 枚举 [StandardIpmFolder](../../com.aspose.email/standardipmfolder) 的值。 |
| createHierarchy | boolean | 如果设置为 true，则可以使用字符串表示法创建文件夹层次结构。反斜杠 ('\\\\') 用作路径分隔符。 |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A [FolderInfo](../../com.aspose.email/folderinfo) object that represents a standard IPM folder.
### deleteItem(String entryId) {#deleteItem-java.lang.String-}
```
public final void deleteItem(String entryId)
```


根据其 entryId 删除项目（文件夹或消息）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String |  |

### dispose() {#dispose--}
```
public final void dispose()
```


执行应用程序定义的任务，以释放、释放或重置非托管资源。

### enumerateMessages(String entryId) {#enumerateMessages-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages(String entryId)
```


公开枚举器，支持对文件夹中消息的迭代。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 表示父文件夹条目 ID 的字符串。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> -  System.Collections.Generic.IEnumerableltTgt，表示遍历文件夹中消息的枚举器。
### enumerateMessages(String entryId, int startIndex, int count) {#enumerateMessages-java.lang.String-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MessageInfo> enumerateMessages(String entryId, int startIndex, int count)
```


公开枚举器，支持对文件夹中消息的迭代。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 表示父文件夹条目 ID 的字符串。 |
| startIndex | int | 起始消息索引。 |
| count | int | 将检索的消息数量。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MessageInfo> -  System.Collections.Generic.IEnumerableltTgt，表示遍历文件夹中消息的枚举器。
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
### extractAttachments(MessageInfo messageInfo) {#extractAttachments-com.aspose.email.MessageInfo-}
```
public final MapiAttachmentCollection extractAttachments(MessageInfo messageInfo)
```


提取附件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | [MessageInfo](../../com.aspose.email/messageinfo) | 消息信息。 |

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) - The [MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) that represents the collection of attachments.
### extractAttachments(String entryId) {#extractAttachments-java.lang.String-}
```
public final MapiAttachmentCollection extractAttachments(String entryId)
```


提取附件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 消息 entryId。 |

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) - The [MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) that represents the collection of attachments.
### extractMessage(byte[] entryId) {#extractMessage-byte---}
```
public final MapiMessage extractMessage(byte[] entryId)
```


从 PST 获取消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | byte[] | 消息的 EntryId。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A MapiMessage object.
### extractMessage(MessageInfo messageInfo) {#extractMessage-com.aspose.email.MessageInfo-}
```
public final MapiMessage extractMessage(MessageInfo messageInfo)
```


从 PST 获取消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | [MessageInfo](../../com.aspose.email/messageinfo) | 表示消息信息的 MessageInfo 对象。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A MapiMessage object.
### extractMessage(String entryId) {#extractMessage-java.lang.String-}
```
public final MapiMessage extractMessage(String entryId)
```


从 PST 获取消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | EntryId 的字符串表示。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A MapiMessage object.
### extractProperty(byte[] entryId, long tag) {#extractProperty-byte---long-}
```
public final MapiProperty extractProperty(byte[] entryId, long tag)
```


获取项目的指定属性，而无需完整提取项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | byte[] | 项的 entry id。 |
|  | tag | long | 属性标签。 |

--------------------

如果未找到属性，则返回 null。 |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - The MapiProperty.
### extractRecipients(MessageInfo messageInfo) {#extractRecipients-com.aspose.email.MessageInfo-}
```
public final MapiRecipientCollection extractRecipients(MessageInfo messageInfo)
```


提取收件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfo | [MessageInfo](../../com.aspose.email/messageinfo) | 消息信息。 |

**Returns:**
[MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) - The [MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) that represents the collection of recipients.
### extractRecipients(String entryId) {#extractRecipients-java.lang.String-}
```
public final MapiRecipientCollection extractRecipients(String entryId)
```


提取收件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 消息 entryId。 |

**Returns:**
[MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) - The [MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) that represents the collection of recipients.
### findAndExtractSoftDeletedItems() {#findAndExtractSoftDeletedItems--}
```
public final System.Collections.Generic.IGenericList<RestoredItemEntry> findAndExtractSoftDeletedItems()
```


查找并提取 PST 中软删除的消息。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.RestoredItemEntry> - 一个包含 [RestoredItemEntry](../../com.aspose.email/restoreditementry) 对象的列表，每个对象包含一个已软删除的消息以及其原始所在文件夹的 Id。
### findMessages(String parentEntryId) {#findMessages-java.lang.String-}
```
public final System.Collections.Generic.IGenericList<String> findMessages(String parentEntryId)
```


查找当前文件夹的消息标识符。如果在读取损坏的 pst 时 GetContents 和 EnumerateMessages 方法可能抛出异常，这可能会很有用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentEntryId | java.lang.String | 父文件夹的条目 ID。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<java.lang.String> - 条目 ID 的集合。
### findSubfolders(String parentEntryId) {#findSubfolders-java.lang.String-}
```
public final System.Collections.Generic.IGenericList<String> findSubfolders(String parentEntryId)
```


查找当前文件夹的子文件夹标识符。如果在读取损坏的 pst 时 GetSubfolders 和 EnumerateFolders 方法可能抛出异常，这可能会很有用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentEntryId | java.lang.String | 父文件夹的条目 ID。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<java.lang.String> - 条目 ID 的集合。
### fromFile(String fileName) {#fromFile-java.lang.String-}
```
public static PersonalStorage fromFile(String fileName)
```


从文件加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | fileName | java.lang.String | .pst 文件的名称。 |

--------------------

默认情况下，pst 将支持写入。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromFile(String fileName, boolean writable) {#fromFile-java.lang.String-boolean-}
```
public static PersonalStorage fromFile(String fileName, boolean writable)
```


从文件加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | .pst 文件的名称。 |
| writable | boolean | 如果设置为 true，则 pst 文件将支持写入，否则将以只读模式打开。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromFile(String fileName, PersonalStorageLoadOptions loadOptions) {#fromFile-java.lang.String-com.aspose.email.PersonalStorageLoadOptions-}
```
public static PersonalStorage fromFile(String fileName, PersonalStorageLoadOptions loadOptions)
```


从文件加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | .pst 文件的名称。 |
| loadOptions | [PersonalStorageLoadOptions](../../com.aspose.email/personalstorageloadoptions) | 加载选项。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(System.IO.Stream stream) {#fromStream-com.aspose.ms.System.IO.Stream-}
```
public static PersonalStorage fromStream(System.IO.Stream stream)
```


从流加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | stream | com.aspose.ms.System.IO.Stream | System.IO.Stream。 |

--------------------

默认情况下，pst 将支持写入。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(System.IO.Stream stream, boolean writable) {#fromStream-com.aspose.ms.System.IO.Stream-boolean-}
```
public static PersonalStorage fromStream(System.IO.Stream stream, boolean writable)
```


从流加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | System.IO.Stream。 |
| writable | boolean | 如果设置为 true，则 pst 将支持写入，否则将以只读模式打开。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(System.IO.Stream stream, PersonalStorageLoadOptions loadOptions) {#fromStream-com.aspose.ms.System.IO.Stream-com.aspose.email.PersonalStorageLoadOptions-}
```
public static PersonalStorage fromStream(System.IO.Stream stream, PersonalStorageLoadOptions loadOptions)
```


从流加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | System.IO.Stream。 |
| loadOptions | [PersonalStorageLoadOptions](../../com.aspose.email/personalstorageloadoptions) | 加载选项。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(InputStream stream) {#fromStream-java.io.InputStream-}
```
public static PersonalStorage fromStream(InputStream stream)
```


从流加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | stream | java.io.InputStream | System.IO.Stream。 |

--------------------

默认情况下，pst 将支持写入。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(InputStream stream, boolean writable) {#fromStream-java.io.InputStream-boolean-}
```
public static PersonalStorage fromStream(InputStream stream, boolean writable)
```


从流加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | System.IO.Stream。 |
| writable | boolean | 如果设置为 true，则 pst 将支持写入，否则将以只读模式打开。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### fromStream(InputStream stream, PersonalStorageLoadOptions loadOptions) {#fromStream-java.io.InputStream-com.aspose.email.PersonalStorageLoadOptions-}
```
public static PersonalStorage fromStream(InputStream stream, PersonalStorageLoadOptions loadOptions)
```


从流加载 PST。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | System.IO.Stream。 |
| loadOptions | [PersonalStorageLoadOptions](../../com.aspose.email/personalstorageloadoptions) | 加载选项。 |

**Returns:**
[PersonalStorage](../../com.aspose.email/personalstorage) - A PersonalStorage object that represents the current PST.
### getCategories() {#getCategories--}
```
public final List<PstItemCategory> getCategories()
```


检索 PST 项目类别列表，每个类别包含名称和关联颜色。

**Returns:**
java.util.List<com.aspose.email.PstItemCategory> - 包含所有可用类别的 List\\{PstItemCategory\\}。如果存储中至少有一个项目被分配了该类别，则列表非空。如果未找到类别或发生错误，列表可能为空。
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


从 PST 获取个人文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | byte[] | 条目 ID。 |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A FolderInfo object.
### getFolderById(String entryIdString) {#getFolderById-java.lang.String-}
```
public final FolderInfo getFolderById(String entryIdString)
```


从 PST 获取个人文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryIdString | java.lang.String | 条目 ID 的字符串表示。 |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A FolderInfo object.
### getFormat() {#getFormat--}
```
public final int getFormat()
```


获取文件格式。

值：指定文件格式的 [FileFormat](../../com.aspose.email/fileformat)。

--------------------

现在已支持 .pst 和 .ost 文件格式。

**Returns:**
int
### getParentFolder(byte[] entryId) {#getParentFolder-byte---}
```
public final FolderInfo getParentFolder(byte[] entryId)
```


获取消息的父文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | byte[] | 消息或文件夹的条目 ID。 |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The parent folder[FolderInfo](../../com.aspose.email/folderinfo) of message.
### getParentFolder(String entryIdString) {#getParentFolder-java.lang.String-}
```
public final FolderInfo getParentFolder(String entryIdString)
```


获取消息的父文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryIdString | java.lang.String | 消息或文件夹的条目 ID 的字符串表示。 |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - The parent folder[FolderInfo](../../com.aspose.email/folderinfo) of message.
### getPredefinedFolder(int defaultFolder) {#getPredefinedFolder-int-}
```
public final FolderInfo getPredefinedFolder(int defaultFolder)
```


从 PST 获取标准的个人消息 (IPM) 文件夹。Outlook 可以创建多个默认文件夹，例如发件箱、已删除项、已发送项等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| defaultFolder | int | 枚举 [StandardIpmFolder](../../com.aspose.email/standardipmfolder) 的值。 |

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo) - A [FolderInfo](../../com.aspose.email/folderinfo) object that represents a standard IPM folder.
### getRootFolder() {#getRootFolder--}
```
public final FolderInfo getRootFolder()
```


获取 PST 的根文件夹。

值：表示根文件夹的 [FolderInfo](../../com.aspose.email/folderinfo)。

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo)
### getStore() {#getStore--}
```
public final MessageStore getStore()
```


获取 PST 消息存储。

值：大致相当于邮箱顶部的 [MessageStore](../../com.aspose.email/messagestore)。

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


获取一个值，指示 PST 文件格式是否为 Unicode。PST 文件格式有两个版本：Unicode 和 ANSI。

**Returns:**
boolean
### load(System.IO.Stream stream) {#load-com.aspose.ms.System.IO.Stream-}
```
public final boolean load(System.IO.Stream stream)
```


从流加载 PST。此方法在使用构造函数创建 PersonalStorage 对象时使用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | System.IO.Stream。 |

**Returns:**
boolean
### load(InputStream stream) {#load-java.io.InputStream-}
```
public final boolean load(InputStream stream)
```


从流加载 PST。此方法在使用构造函数创建 PersonalStorage 对象时使用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | System.IO.Stream。 |

**Returns:**
boolean - 如果文件已成功加载且可以进一步遍历，则为 'true'；否则为 false。
### load(String fileName) {#load-java.lang.String-}
```
public final boolean load(String fileName)
```


从文件加载 PST。此方法在使用构造函数创建 PersonalStorage 对象时使用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | .pst 文件的名称。 |

**Returns:**
boolean - 如果文件已成功加载且可以进一步遍历，则为 'true'；否则为 false。
### mergeWith(InputStream[] sourceStreams) {#mergeWith-java.io.InputStream---}
```
public final void mergeWith(InputStream[] sourceStreams)
```


将 pst 存储与一个或多个其他 pst 流合并。因此，合并后的流是来源。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceStreams | java.io.InputStream[] | 源流。 |

### mergeWith(String[] sourceFileNames) {#mergeWith-java.lang.String---}
```
public final void mergeWith(String[] sourceFileNames)
```


将 pst 存储与一个或多个其他 pst 文件合并。因此，合并后的文件是来源。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFileNames | java.lang.String[] | 源文件名。 |

### moveItem(FolderInfo folder, FolderInfo newFolder) {#moveItem-com.aspose.email.FolderInfo-com.aspose.email.FolderInfo-}
```
public final void moveItem(FolderInfo folder, FolderInfo newFolder)
```


将指定文件夹移动到当前 pst 中的新父文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | [FolderInfo](../../com.aspose.email/folderinfo) | 要移动的文件夹。 |
| newFolder | [FolderInfo](../../com.aspose.email/folderinfo) | 新的父文件夹。 |

### moveItem(MessageInfo message, FolderInfo newFolder) {#moveItem-com.aspose.email.MessageInfo-com.aspose.email.FolderInfo-}
```
public final void moveItem(MessageInfo message, FolderInfo newFolder)
```


将指定消息移动到当前 pst 中的新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MessageInfo](../../com.aspose.email/messageinfo) | 要移动的邮件。 |
| newFolder | [FolderInfo](../../com.aspose.email/folderinfo) | 邮件的新文件夹。 |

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


将当前对象以指定的文件格式保存到流中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 要保存的流。 |
|  | format | int | 要使用的 [FileFormat](../../com.aspose.email/fileformat)。 |

--------------------

它用于快速的 OST 到 PST 转换。该方法不支持由 MS Office 2013 及更高版本创建的 OST 的转换。要转换更高版本的 OST，请创建一个新 PST 并使用 \#mergeWith(Stream[]).mergeWith(Stream[]) 方法。 |

### saveAs(String fileName, int format) {#saveAs-java.lang.String-int-}
```
public final void saveAs(String fileName, int format)
```


将当前对象以指定的文件格式保存到另一个文件中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | 要保存的文件名。 |
|  | format | int | 保存文件时要使用的 [FileFormat](../../com.aspose.email/fileformat)。 |

--------------------

它用于快速的 OST 到 PST 转换。该方法不支持由 MS Office 2013 及更高版本创建的 OST 的转换。要转换更高版本的 OST，请创建一个新 PST 并使用 \#mergeWith(String[]).mergeWith(String[]) 方法。 |

### saveMessageToFile(String entryId, String fileName) {#saveMessageToFile-java.lang.String-java.lang.String-}
```
public void saveMessageToFile(String entryId, String fileName)
```


saveMessageToFile.

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 一个 java.lang.String 对象。 |
| fileName | java.lang.String | 一个 java.lang.String 对象。 |

### saveMessageToStream(String entryId, OutputStream stream) {#saveMessageToStream-java.lang.String-java.io.OutputStream-}
```
public final void saveMessageToStream(String entryId, OutputStream stream)
```


将消息（使用指定的 entryID）保存到流中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 条目 ID。 |
| stream | java.io.OutputStream | 用于写入的流。 |

### splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String path) {#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-}
```
public final void splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String path)
```


根据条件拆分 pst 存储。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| criteria | com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MailQuery> | 表示 pst 拆分标准的 [MailQuery](../../com.aspose.email/mailquery) 集合。 |
| 路径 | java.lang.String | 将创建块的文件夹路径。 |

### splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String partFileNamePrefix, String path) {#splitInto-com.aspose.ms.System.Collections.Generic.IGenericList-com.aspose.email.MailQuery--java.lang.String-java.lang.String-}
```
public final void splitInto(System.Collections.Generic.IGenericList<MailQuery> criteria, String partFileNamePrefix, String path)
```


根据条件拆分 pst 存储。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| criteria | com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MailQuery> | 表示 pst 拆分标准的 [MailQuery](../../com.aspose.email/mailquery) 集合。 |
| partFileNamePrefix | java.lang.String | 要添加到每个 pst 部分文件名的前缀。如果提供，该前缀将添加到每个文件名的开头。如果未提供（null 或为空），则 pst 部分将不带前缀创建。pst 文件名使用以下模板生成：\{prefix\}\_part\{number\}.pst - \{prefix\}: 由 partFileNamePrefix 参数提供的文件名前缀。如果未提供，此部分将被省略。- \{number\}: 块文件的编号。 |
| 路径 | java.lang.String | 将创建块的文件夹路径。 |

### splitInto(long chunkSize, String path) {#splitInto-long-java.lang.String-}
```
public final void splitInto(long chunkSize, String path)
```


将 pst 存储拆分为更小的部分。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | long | 块的大致大小（字节）。 |
| 路径 | java.lang.String | 将创建块的文件夹路径。 |

### splitInto(long chunkSize, String partFileNamePrefix, String path) {#splitInto-long-java.lang.String-java.lang.String-}
```
public final void splitInto(long chunkSize, String partFileNamePrefix, String path)
```


将 pst 存储拆分为更小的部分。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | long | 块的大致大小（字节）。 |
|  | partFileNamePrefix | java.lang.String | 要添加到每个 pst 部分文件名的前缀。如果提供，该前缀将添加到每个文件名的开头。如果未提供（null 或为空），则 pst 部分将不带前缀创建。 |

--------------------

pst 文件名使用以下模板生成：\{prefix\}\_part\{number\}.pst - \{prefix\}: 由 partFileNamePrefix 参数提供的文件名前缀。如果未提供，此部分将被省略。- \{number\}: 块文件的编号。 |
| 路径 | java.lang.String | 将创建块的文件夹路径。 |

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


获取与指定 entry ID 关联的文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryIdString | java.lang.String | 表示条目 ID 的字符串。 |
| folder | [FolderInfo\[\]](../../com.aspose.email/folderinfo) | 当此方法返回 true 时，包含与指定 ID 关联的 [FolderInfo](../../com.aspose.email/folderinfo) 对象。 |

**Returns:**
boolean - 如果成功找到文件夹则为 true；否则为 false。
### tryToSaveMessage(String entryId, OutputStream stream) {#tryToSaveMessage-java.lang.String-java.io.OutputStream-}
```
public final SaveResult tryToSaveMessage(String entryId, OutputStream stream)
```


将消息（使用指定的 entryID）保存到流中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | java.lang.String | 条目 ID。 |
| stream | java.io.OutputStream | 用于写入的流。 |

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

