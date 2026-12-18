---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader 类"
linktitle: "MboxStorageReader"
articleTitle: "MboxStorageReader"
second_title: "Aspose.Email for C++"
description: "表示 MBOX 文件并提供读取和提取消息的方法。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage.mbox/mboxstoragereader/
---

## MboxStorageReader class

表示一个 MBOX 文件，并提供读取和提取消息的方法。MBOX 文件格式用于存储电子邮件消息的集合。

以下提供的代码旨在使用 MboxStorageReader 类处理存储在 MBOX 文件中的电子邮件消息。

```csharp
// 使用工厂方法 'CreateReader' 创建 MboxStorageReader 的实例。
var mbox = MboxStorageReader.CreateReader("storage.mbox", new MboxLoadOptions());
 
// 遍历 mbox 存储中的每个消息信息对象。
foreach (var mboxMessageInfo in mbox.EnumerateMessageInfo())
{
    Console.WriteLine($"Subject: {mboxMessageInfo.Subject}");
    Console.WriteLine($"From: {mboxMessageInfo.From}");
    Console.WriteLine($"To: {mboxMessageInfo.To}");
 
 // 使用消息的唯一条目 ID 从 MBOX 存储中提取完整的 MIME 消息对象。
    var eml = mbox.ExtractMessage(mboxMessageInfo.EntryId, new EmlLoadOptions());
 
 // 将提取的 MIME 消息保存为 .eml 文件。
    eml.Save($"{eml.Subject}.eml");
}
```

```vb
' Create an instance of the MboxStorageReader using the factory method 'CreateReader'.
Dim mbox As MboxStorageReader = MboxStorageReader.CreateReader("storage.mbox", New MboxLoadOptions())
 
' Iterate through each message info object in the mbox storage.
For Each mboxMessageInfo As var In mbox.EnumerateMessageInfo()
    Console.WriteLine($"Subject: {mboxMessageInfo.Subject}")
    Console.WriteLine($"From: {mboxMessageInfo.From}")
    Console.WriteLine($"To: {mboxMessageInfo.To}")
 
 ' Extract the full MIME message object from the MBOX storage using the message's unique entry ID.
    Dim eml As var = mbox.ExtractMessage(mboxMessageInfo.EntryId, New EmlLoadOptions())
 
 ' Save the extracted MIME message as an .eml file.
    eml.Save($"{eml.Subject}.eml")
Next
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MboxStorageReader (2 overloads)](./mboxstoragereader/) | 初始化一个新的 MboxStorageReader 类实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ByteArrayStartsFromMarker](./bytearraystartsfrommarker/) | 检查数组是否从给定标记开始。 |
| [Cancel](./cancel/) | 此方法用于中断拆分操作。 |
| [ContainsAsctime](./containsasctime/) | 确定指定的行是否包含 asctime 字符串。 |
| [CreateReader (2 overloads)](./createreader/) | 创建读取器的实例。 |
| [Dispose (2 overloads)](./dispose/) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [EnumerateMessageInfo (3 overloads)](./enumeratemessageinfo/) | 公开枚举器，支持对存储中消息的迭代。 |
| [EnumerateMessages (6 overloads)](./enumeratemessages/) | 公开枚举器，支持对存储中消息的迭代。 |
| [ExtractMessage](./extractmessage/) | 从 MBOX 获取消息。 |
| [get_BaseStream](./get_basestream/) | 获取基础流。 |
| [get_CurrentDataSize](./get_currentdatasize/) | 获取 ReadNextMessage 方法读取的字节数。 |
| [GetTotalItemsCount](./gettotalitemscount/) | 返回存储中的消息数量。 |
| [GetVentureLicenseState](./getventurelicensestate/) |  |
| [NextMessage (2 overloads)](./nextmessage/) | 获取下一个消息信息。 |
| [ReadLine](./readline/) | 从流中读取一行。 |
| [ReadNextMessage (5 overloads)](./readnextmessage/) | 从底层存储流读取下一个消息。 |
| [set_CurrentDataSize](./set_currentdatasize/) | 获取 ReadNextMessage 方法读取的字节数。 |
| [SetPositionByIndex](./setpositionbyindex/) | 在 Aspose::Email::Storage::Mbox::MboxrdStorageReader 和 Aspose::Email::Storage::Mbox::MboxoStorageReader 中实现。 |
| [SplitInto (2 overloads)](./splitinto/) | 将 mbox 存储拆分为更小的部分。 |
| [MboxoStorageReader](./mboxostoragereader/) |  |
| [MboxrdStorageReader](./mboxrdstoragereader/) |  |
| [EmlCopied](./emlcopied/) | 在 SplitInto(long, string) 方法中成功复制 MailMessage 对象后触发的事件。 |
| [EmlCopying](./emlcopying/) | 在 SplitInto(long, string) 方法中 MailMessage 对象复制过程之前触发的事件。 |
| [EmptyFromMarkerCR](./emptyfrommarkercr/) |  |
| [EmptyFromMarkerCRLF](./emptyfrommarkercrlf/) |  |
| [EmptyFromMarkerLF](./emptyfrommarkerlf/) |  |
| [FromMarker](./frommarker/) | “From ” 标记表示消息的开始。 |
| [MboxFileCreated](./mboxfilecreated/) | 在 SplitInto(long, string) 方法期间创建新 MBOX 文件时触发的事件。 |
| [MboxFileFilled](./mboxfilefilled/) | 在 SplitInto(long, string) 方法中向 MBOX 文件填充数据后触发的事件。 |
| [MboxoMarker](./mboxomarker/) | mbox 格式使用单个空行后跟字符串 'From '（带空格）来分隔消息。mboxo 格式中，消息分隔符中的发件人电子邮件地址被常量字符串 '???@???' 替代，即 'From ???@???'。 |
| [msgCount](./msgcount/) |  |
| [mVentureLicense](./mventurelicense/) |  |
| [preferredTextEncoding](./preferredtextencoding/) |  |

