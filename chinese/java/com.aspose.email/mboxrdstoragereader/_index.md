---
title: "MboxrdStorageReader"
second_title: "Aspose.Email for Java API 参考"
description: "表示 mboxrd 格式的存储读取器，此格式被 Thunderbird 和其他邮件客户端使用。"
type: docs
weight: 509
url: /zh/java/com.aspose.email/mboxrdstoragereader/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MboxStorageReader](../../com.aspose.email/mboxstoragereader)
```
public final class MboxrdStorageReader extends MboxStorageReader
```

表示 mboxrd 格式的存储读取器，该格式被 Thunderbird 和其他邮件客户端使用。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [MboxrdStorageReader(InputStream stream, MboxLoadOptions options)](#MboxrdStorageReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-) | 初始化 [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader) 类的新实例。 |
| [MboxrdStorageReader(System.IO.Stream stream, MboxLoadOptions options)](#MboxrdStorageReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-) | 初始化 [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader) 类的新实例。 |
| [MboxrdStorageReader(String fileName, MboxLoadOptions options)](#MboxrdStorageReader-java.lang.String-com.aspose.email.MboxLoadOptions-) | 初始化 [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [cancel()](#cancel--) | 如果 splitInto 正在异步运行，此方法用于中断拆分操作。 |
| [close()](#close--) |  |
| [createReader(System.IO.Stream stream, MboxLoadOptions options)](#createReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-) | 创建读取器的实例。 |
| [createReader(InputStream stream, MboxLoadOptions options)](#createReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-) | 创建读取器的实例。 |
| [createReader(String fileName, MboxLoadOptions options)](#createReader-java.lang.String-com.aspose.email.MboxLoadOptions-) | 创建读取器的实例。 |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [enumerateMessageInfo()](#enumerateMessageInfo--) | 公开枚举器，支持对存储中消息的迭代。 |
| [enumerateMessageInfo(MailQuery query)](#enumerateMessageInfo-com.aspose.email.MailQuery-) | 枚举匹配指定查询的消息信息。 |
| [enumerateMessageInfo(int startIndex, int count)](#enumerateMessageInfo-int-int-) | 枚举从给定索引开始的指定数量的消息信息条目。 |
| [enumerateMessages()](#enumerateMessages--) | 公开枚举器，支持对存储中消息的迭代。 |
| [enumerateMessages(EmlLoadOptions options)](#enumerateMessages-com.aspose.email.EmlLoadOptions-) | 公开枚举器，支持对存储中消息的迭代。 |
| [enumerateMessages(EmlLoadOptions options, MailQuery query)](#enumerateMessages-com.aspose.email.EmlLoadOptions-com.aspose.email.MailQuery-) | 使用提供的加载选项枚举匹配指定查询的邮件消息。 |
| [enumerateMessages(EmlLoadOptions options, int startIndex, int count)](#enumerateMessages-com.aspose.email.EmlLoadOptions-int-int-) | 使用提供的加载选项，从给定索引开始枚举指定数量的邮件消息。 |
| [enumerateMessages(MailQuery query)](#enumerateMessages-com.aspose.email.MailQuery-) | 枚举匹配指定查询的邮件消息。 |
| [enumerateMessages(int startIndex, int count)](#enumerateMessages-int-int-) | 枚举指定数量的邮件消息，从给定的索引开始。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [extractMessage(String id, EmlLoadOptions options)](#extractMessage-java.lang.String-com.aspose.email.EmlLoadOptions-) | 从 MBOX 获取消息。 |
| [getClass()](#getClass--) |  |
| [getCurrentDataSize()](#getCurrentDataSize--) | 获取 ReadNextMessage 方法读取的字节数。 |
| [getEmlCopiedEventHandler()](#getEmlCopiedEventHandler--) | 在 \#splitInto(long,String).splitInto(long,String) 方法中成功复制 [MailMessage](../../com.aspose.email/mailmessage) 对象后发生的事件。 |
| [getEmlCopyingEventHandler()](#getEmlCopyingEventHandler--) | 在 \#splitInto(long,String).splitInto(long,String) 方法中 [MailMessage](../../com.aspose.email/mailmessage) 对象复制过程之前发生的事件。 |
| [getMboxFileCreatedEventHandler()](#getMboxFileCreatedEventHandler--) | 在 \#splitInto(long,String).splitInto(long,String) 方法期间创建新的 MBOX 文件时发生的事件。 |
| [getMboxFileFilledEventHandler()](#getMboxFileFilledEventHandler--) | 在 \#splitInto(long,String).splitInto(long,String) 方法中向 MBOX 文件填充数据后发生的事件。 |
| [getTotalItemsCount()](#getTotalItemsCount--) | 返回存储中的消息数量。 |
| [hashCode()](#hashCode--) |  |
| [nextMessage()](#nextMessage--) | 获取下一条消息信息。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [readNextMessage()](#readNextMessage--) | 从底层存储流读取下一条消息。 |
| [readNextMessage(EmlLoadOptions options)](#readNextMessage-com.aspose.email.EmlLoadOptions-) | 从底层存储流读取下一条消息。 |
| [readNextMessage(String[] fromMarker)](#readNextMessage-java.lang.String---) | 从底层存储流读取下一条消息。 |
| [readNextMessage(String[] fromMarker, EmlLoadOptions options)](#readNextMessage-java.lang.String---com.aspose.email.EmlLoadOptions-) | 从底层存储流读取下一条消息。 |
| [setEmlCopiedEventHandler(MimeItemCopyEventHandler value)](#setEmlCopiedEventHandler-com.aspose.email.MimeItemCopyEventHandler-) | 在 \#splitInto(long,String).splitInto(long,String) 方法中成功复制 [MailMessage](../../com.aspose.email/mailmessage) 对象后发生的事件。 |
| [setEmlCopyingEventHandler(MimeItemCopyEventHandler value)](#setEmlCopyingEventHandler-com.aspose.email.MimeItemCopyEventHandler-) | 在 \#splitInto(long,String).splitInto(long,String) 方法中 [MailMessage](../../com.aspose.email/mailmessage) 对象复制过程之前发生的事件。 |
| [setMboxFileCreatedEventHandler(NewStorageEventHandler value)](#setMboxFileCreatedEventHandler-com.aspose.email.NewStorageEventHandler-) | 在 \#splitInto(long,String).splitInto(long,String) 方法期间创建新的 MBOX 文件时发生的事件。 |
| [setMboxFileFilledEventHandler(NewStorageEventHandler value)](#setMboxFileFilledEventHandler-com.aspose.email.NewStorageEventHandler-) | 在 \#splitInto(long,String).splitInto(long,String) 方法中向 MBOX 文件填充数据后发生的事件。 |
| [splitInto(long chunkSize, String outputPath)](#splitInto-long-java.lang.String-) | 将 mbox 存储拆分为更小的部分。 |
| [splitInto(long chunkSize, String outputPath, String partFileNamePrefix)](#splitInto-long-java.lang.String-java.lang.String-) | 将 mbox 存储拆分为更小的部分。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MboxrdStorageReader(InputStream stream, MboxLoadOptions options) {#MboxrdStorageReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-}
```
public MboxrdStorageReader(InputStream stream, MboxLoadOptions options)
```


初始化 [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 该流。 |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | 加载 Mbox 存储时的附加选项[MboxLoadOptions](../../com.aspose.email/mboxloadoptions)。 |

### MboxrdStorageReader(System.IO.Stream stream, MboxLoadOptions options) {#MboxrdStorageReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-}
```
public MboxrdStorageReader(System.IO.Stream stream, MboxLoadOptions options)
```


初始化 [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | 该流。 |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | 加载 Mbox 存储时的附加选项[MboxLoadOptions](../../com.aspose.email/mboxloadoptions)。 |

### MboxrdStorageReader(String fileName, MboxLoadOptions options) {#MboxrdStorageReader-java.lang.String-com.aspose.email.MboxLoadOptions-}
```
public MboxrdStorageReader(String fileName, MboxLoadOptions options)
```


初始化 [MboxrdStorageReader](../../com.aspose.email/mboxrdstoragereader) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | 文件名。 |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | 加载 Mbox 存储时的附加选项[MboxLoadOptions](../../com.aspose.email/mboxloadoptions)。 |

### cancel() {#cancel--}
```
public final void cancel()
```


如果 splitInto 正在异步运行，此方法用于中断拆分操作。

### close() {#close--}
```
public void close()
```




### createReader(System.IO.Stream stream, MboxLoadOptions options) {#createReader-com.aspose.ms.System.IO.Stream-com.aspose.email.MboxLoadOptions-}
```
public static MboxStorageReader createReader(System.IO.Stream stream, MboxLoadOptions options)
```


创建读取器的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | 该流。 |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | 加载 Mbox 存储时的附加选项[MboxLoadOptions](../../com.aspose.email/mboxloadoptions)。 |

**Returns:**
[MboxStorageReader](../../com.aspose.email/mboxstoragereader) - 
### createReader(InputStream stream, MboxLoadOptions options) {#createReader-java.io.InputStream-com.aspose.email.MboxLoadOptions-}
```
public static MboxStorageReader createReader(InputStream stream, MboxLoadOptions options)
```


创建读取器的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 该流。 |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | 加载 Mbox 存储时的附加选项[MboxLoadOptions](../../com.aspose.email/mboxloadoptions)。 |

**Returns:**
[MboxStorageReader](../../com.aspose.email/mboxstoragereader) - 
### createReader(String fileName, MboxLoadOptions options) {#createReader-java.lang.String-com.aspose.email.MboxLoadOptions-}
```
public static MboxStorageReader createReader(String fileName, MboxLoadOptions options)
```


创建读取器的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String |  |
| options | [MboxLoadOptions](../../com.aspose.email/mboxloadoptions) | 加载 Mbox 存储时的附加选项[MboxLoadOptions](../../com.aspose.email/mboxloadoptions)。 |

**Returns:**
[MboxStorageReader](../../com.aspose.email/mboxstoragereader) - 
### dispose() {#dispose--}
```
public final void dispose()
```


执行应用程序定义的任务，以释放、释放或重置非托管资源。

### enumerateMessageInfo() {#enumerateMessageInfo--}
```
public final System.Collections.Generic.IGenericEnumerable<MboxMessageInfo> enumerateMessageInfo()
```


公开枚举器，支持对存储中消息的迭代。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MboxMessageInfo> -  System.Collections.Generic.IEnumerableltTgt ，表示遍历存储中消息的枚举器。
### enumerateMessageInfo(MailQuery query) {#enumerateMessageInfo-com.aspose.email.MailQuery-}
```
public final System.Collections.Generic.IGenericEnumerable<MboxMessageInfo> enumerateMessageInfo(MailQuery query)
```


枚举匹配指定查询的消息信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | 用于过滤消息的 [MailQuery](../../com.aspose.email/mailquery)。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MboxMessageInfo> - 一个可枚举的集合，包含符合指定查询的 [MboxMessageInfo](../../com.aspose.email/mboxmessageinfo) 实例。如果没有匹配的消息，集合可能为空。
### enumerateMessageInfo(int startIndex, int count) {#enumerateMessageInfo-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MboxMessageInfo> enumerateMessageInfo(int startIndex, int count)
```


枚举从给定索引开始的指定数量的消息信息条目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | int | 要检索的第一条消息的零基索引。如果 startIndex 大于或等于项目总数，则会抛出 ArgumentOutOfRangeException。 |
| count | int | 要检索的消息信息条目的最大数量。如果设置为 -1，则会读取从起始索引开始的所有消息。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MboxMessageInfo> - 一个可枚举的集合，包含从指定索引开始的 [MboxMessageInfo](../../com.aspose.email/mboxmessageinfo) 实例。如果在指定范围内没有消息，集合可能为空。
### enumerateMessages() {#enumerateMessages--}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages()
```


公开枚举器，支持对存储中消息的迭代。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> -  System.Collections.Generic.IEnumerableltTgt ，表示遍历存储中消息的枚举器。
### enumerateMessages(EmlLoadOptions options) {#enumerateMessages-com.aspose.email.EmlLoadOptions-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(EmlLoadOptions options)
```


公开枚举器，支持对存储中消息的迭代。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | 在从 Mbox 存储读取消息时指定 [EmlLoadOptions](../../com.aspose.email/emlloadoptions)。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> -  System.Collections.Generic.IEnumerableltTgt ，表示遍历存储中消息的枚举器。
### enumerateMessages(EmlLoadOptions options, MailQuery query) {#enumerateMessages-com.aspose.email.EmlLoadOptions-com.aspose.email.MailQuery-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(EmlLoadOptions options, MailQuery query)
```


使用提供的加载选项枚举匹配指定查询的邮件消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | 指定如何读取 EML 的 [EmlLoadOptions](../../com.aspose.email/emlloadoptions)。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 用于过滤消息的 [MailQuery](../../com.aspose.email/mailquery)。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - 一个可枚举的集合，包含符合指定查询的 [MailMessage](../../com.aspose.email/mailmessage) 实例。如果没有匹配的消息，集合可能为空。
### enumerateMessages(EmlLoadOptions options, int startIndex, int count) {#enumerateMessages-com.aspose.email.EmlLoadOptions-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(EmlLoadOptions options, int startIndex, int count)
```


使用提供的加载选项，从给定索引开始枚举指定数量的邮件消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | 指定如何加载 EML 文件的 [EmlLoadOptions](../../com.aspose.email/emlloadoptions)。 |
| startIndex | int | 要检索的第一条消息的零基索引。如果 startIndex 大于或等于项目总数，则会抛出 ArgumentOutOfRangeException。 |
| count | int | 要检索的最大消息数量。如果设置为 -1，则会读取从起始索引开始的所有消息。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - 一个可枚举的集合，包含从指定索引开始的 [MailMessage](../../com.aspose.email/mailmessage) 实例。如果在指定范围内没有消息，集合可能为空。
### enumerateMessages(MailQuery query) {#enumerateMessages-com.aspose.email.MailQuery-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(MailQuery query)
```


枚举匹配指定查询的邮件消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | 用于过滤消息的 [MailQuery](../../com.aspose.email/mailquery)。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - 一个可枚举的集合，包含符合指定查询的 [MailMessage](../../com.aspose.email/mailmessage) 实例。如果没有匹配的消息，集合可能为空。
### enumerateMessages(int startIndex, int count) {#enumerateMessages-int-int-}
```
public final System.Collections.Generic.IGenericEnumerable<MailMessage> enumerateMessages(int startIndex, int count)
```


枚举指定数量的邮件消息，从给定的索引开始。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | int | 要检索的第一条消息的零基索引。如果 startIndex 大于或等于项目总数，则会抛出 ArgumentOutOfRangeException。 |
| count | int | 要检索的最大消息数量。如果设置为 -1，则会读取从起始索引开始的所有消息。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.email.MailMessage> - 一个可枚举的集合，包含从指定索引开始的 [MailMessage](../../com.aspose.email/mailmessage) 实例。如果在指定范围内没有消息，集合可能为空。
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
### extractMessage(String id, EmlLoadOptions options) {#extractMessage-java.lang.String-com.aspose.email.EmlLoadOptions-}
```
public final MailMessage extractMessage(String id, EmlLoadOptions options)
```


从 MBOX 获取消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | EntryId 的字符串表示。 |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | 在从 Mbox 存储读取消息时指定 [EmlLoadOptions](../../com.aspose.email/emlloadoptions)。 |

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


获取 ReadNextMessage 方法读取的字节数。

**Returns:**
long
### getEmlCopiedEventHandler() {#getEmlCopiedEventHandler--}
```
public final MimeItemCopyEventHandler getEmlCopiedEventHandler()
```


在 \#splitInto(long,String).splitInto(long,String) 方法中成功复制 [MailMessage](../../com.aspose.email/mailmessage) 对象后发生的事件。

**Returns:**
[MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler)
### getEmlCopyingEventHandler() {#getEmlCopyingEventHandler--}
```
public final MimeItemCopyEventHandler getEmlCopyingEventHandler()
```


在 \#splitInto(long,String).splitInto(long,String) 方法中 [MailMessage](../../com.aspose.email/mailmessage) 对象复制过程之前发生的事件。

**Returns:**
[MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler)
### getMboxFileCreatedEventHandler() {#getMboxFileCreatedEventHandler--}
```
public final NewStorageEventHandler getMboxFileCreatedEventHandler()
```


在 \#splitInto(long,String).splitInto(long,String) 方法期间创建新的 MBOX 文件时发生的事件。

**Returns:**
[NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler)
### getMboxFileFilledEventHandler() {#getMboxFileFilledEventHandler--}
```
public final NewStorageEventHandler getMboxFileFilledEventHandler()
```


在 \#splitInto(long,String).splitInto(long,String) 方法中向 MBOX 文件填充数据后发生的事件。

**Returns:**
[NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler)
### getTotalItemsCount() {#getTotalItemsCount--}
```
public int getTotalItemsCount()
```


返回存储中的消息数量。

**Returns:**
int - 返回存储中的消息数量。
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


获取下一条消息信息。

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


从底层存储流读取下一条消息。

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### readNextMessage(EmlLoadOptions options) {#readNextMessage-com.aspose.email.EmlLoadOptions-}
```
public MailMessage readNextMessage(EmlLoadOptions options)
```


从底层存储流读取下一条消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | 在从 Mbox 存储读取消息时指定 [EmlLoadOptions](../../com.aspose.email/emlloadoptions)。 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### readNextMessage(String[] fromMarker) {#readNextMessage-java.lang.String---}
```
public MailMessage readNextMessage(String[] fromMarker)
```


从底层存储流读取下一条消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fromMarker | java.lang.String[] | 在解析 MBox 存储文件时获取 From 标记。 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### readNextMessage(String[] fromMarker, EmlLoadOptions options) {#readNextMessage-java.lang.String---com.aspose.email.EmlLoadOptions-}
```
public MailMessage readNextMessage(String[] fromMarker, EmlLoadOptions options)
```


从底层存储流读取下一条消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fromMarker | java.lang.String[] | 在解析 MBox 存储文件时获取 From 标记。 |
| options | [EmlLoadOptions](../../com.aspose.email/emlloadoptions) | 在从 Mbox 存储读取消息时指定 [EmlLoadOptions](../../com.aspose.email/emlloadoptions)。 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A [MailMessage](../../com.aspose.email/mailmessage) object if it can be read or  **null**  if no more messages are available.
### setEmlCopiedEventHandler(MimeItemCopyEventHandler value) {#setEmlCopiedEventHandler-com.aspose.email.MimeItemCopyEventHandler-}
```
public final void setEmlCopiedEventHandler(MimeItemCopyEventHandler value)
```


在 \#splitInto(long,String).splitInto(long,String) 方法中成功复制 [MailMessage](../../com.aspose.email/mailmessage) 对象后发生的事件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler) |  |

### setEmlCopyingEventHandler(MimeItemCopyEventHandler value) {#setEmlCopyingEventHandler-com.aspose.email.MimeItemCopyEventHandler-}
```
public final void setEmlCopyingEventHandler(MimeItemCopyEventHandler value)
```


在 \#splitInto(long,String).splitInto(long,String) 方法中 [MailMessage](../../com.aspose.email/mailmessage) 对象复制过程之前发生的事件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MimeItemCopyEventHandler](../../com.aspose.email/mimeitemcopyeventhandler) |  |

### setMboxFileCreatedEventHandler(NewStorageEventHandler value) {#setMboxFileCreatedEventHandler-com.aspose.email.NewStorageEventHandler-}
```
public final void setMboxFileCreatedEventHandler(NewStorageEventHandler value)
```


在 \#splitInto(long,String).splitInto(long,String) 方法期间创建新的 MBOX 文件时发生的事件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler) |  |

### setMboxFileFilledEventHandler(NewStorageEventHandler value) {#setMboxFileFilledEventHandler-com.aspose.email.NewStorageEventHandler-}
```
public final void setMboxFileFilledEventHandler(NewStorageEventHandler value)
```


在 \#splitInto(long,String).splitInto(long,String) 方法中向 MBOX 文件填充数据后发生的事件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [NewStorageEventHandler](../../com.aspose.email/newstorageeventhandler) |  |

### splitInto(long chunkSize, String outputPath) {#splitInto-long-java.lang.String-}
```
public final void splitInto(long chunkSize, String outputPath)
```


将 mbox 存储拆分为更小的部分。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | long | 块的大致大小（字节）。 |
| outputPath | java.lang.String | 将创建块的文件夹路径。 |

### splitInto(long chunkSize, String outputPath, String partFileNamePrefix) {#splitInto-long-java.lang.String-java.lang.String-}
```
public final void splitInto(long chunkSize, String outputPath, String partFileNamePrefix)
```


将 mbox 存储拆分为更小的部分。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| chunkSize | long | 块的大致大小（字节）。 |
| outputPath | java.lang.String | 将创建块的文件夹路径。 |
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

