---
title: "类 MboxStorageReader"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Mbox.MboxStorageReader 类。表示一个 MBOX 文件并提供读取和提取消息的方法。MBOX 文件格式用于存储电子邮件消息的集合。"
type: docs
weight: 19040
url: /zh/net/aspose.email.storage.mbox/mboxstoragereader/
---
## MboxStorageReader class

表示 MBOX 文件并提供读取和提取消息的方法。MBOX 文件格式用于存储电子邮件消息集合。

```csharp
public abstract class MboxStorageReader : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [BaseStream](../../aspose.email.storage.mbox/mboxstoragereader/basestream/) { get; } | 获取基础流。 |
| [CurrentDataSize](../../aspose.email.storage.mbox/mboxstoragereader/currentdatasize/) { get; } | 获取由 ReadNextMessage 方法读取的字节数。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateReader](../../aspose.email.storage.mbox/mboxstoragereader/createreader/#createreader)(Stream, MboxLoadOptions) | 创建读取器的实例。 |
| static [CreateReader](../../aspose.email.storage.mbox/mboxstoragereader/createreader/#createreader_1)(string, MboxLoadOptions) | 创建读取器的实例。 |
| [Dispose](../../aspose.email.storage.mbox/mboxstoragereader/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/#enumeratemessageinfo)() | 公开枚举器，支持遍历存储中的消息。 |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/#enumeratemessageinfo_1)(MailQuery) | 枚举与指定查询匹配的消息信息。 |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/#enumeratemessageinfo_2)(int, int) | 枚举指定数量的消息信息条目，从给定索引开始。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages)() | 公开枚举器，支持遍历存储中的消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_1)(EmlLoadOptions) | 公开枚举器，支持遍历存储中的消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_4)(MailQuery) | 枚举与指定查询匹配的邮件消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_2)(EmlLoadOptions, MailQuery) | 使用提供的加载选项，枚举与指定查询匹配的邮件消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_5)(int, int) | 枚举指定数量的邮件消息，从给定索引开始。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_3)(EmlLoadOptions, int, int) | 使用提供的加载选项，枚举指定数量的邮件消息，从给定索引开始。 |
| [ExtractMessage](../../aspose.email.storage.mbox/mboxstoragereader/extractmessage/)(string, EmlLoadOptions) | 从 MBOX 获取消息。 |
| abstract [GetTotalItemsCount](../../aspose.email.storage.mbox/mboxstoragereader/gettotalitemscount/)() | 返回存储中的消息数量。 |
| abstract [NextMessage](../../aspose.email.storage.mbox/mboxstoragereader/nextmessage/)() | 获取下一条消息信息。 |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage)() | 从底层存储流读取下一条消息。 |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage_1)(EmlLoadOptions) | 从底层存储流读取下一条消息。 |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage_2)(out string) | 从底层存储流读取下一条消息。 |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage_3)(out string, EmlLoadOptions) | 从底层存储流读取下一条消息。 |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/#splitinto_2)(long, string) | 将 mbox 存储拆分为更小的部分。 |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/#splitinto_3)(long, string, string) |  |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/#splitintoasync_1)(long, string, CancellationToken) | 将 mbox 存储拆分为更小的部分。 |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/#splitintoasync)(long, string, string, CancellationToken) | 将 mbox 存储拆分为更小的部分。 |
| static [CreateReaderAsync](../../aspose.email.storage.mbox/mboxstoragereader/createreaderasync/#createreaderasync)(Stream, MboxLoadOptions, CancellationToken) | 创建读取器的实例。 |
| static [CreateReaderAsync](../../aspose.email.storage.mbox/mboxstoragereader/createreaderasync/#createreaderasync_1)(string, MboxLoadOptions, CancellationToken) | 创建读取器的实例。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [EmlCopied](../../aspose.email.storage.mbox/mboxstoragereader/emlcopied/) | 在 [`SplitInto`](./splitinto/) 方法中成功复制 [`MailMessage`](../../aspose.email/mailmessage/) 对象后触发的事件。 |
| event [EmlCopying](../../aspose.email.storage.mbox/mboxstoragereader/emlcopying/) | 在 [`SplitInto`](./splitinto/) 方法中复制 [`MailMessage`](../../aspose.email/mailmessage/) 对象之前触发的事件。 |
| event [MboxFileCreated](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilecreated/) | 在 [`SplitInto`](./splitinto/) 方法期间创建新 MBOX 文件时触发的事件。 |
| event [MboxFileFilled](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilefilled/) | 在 [`SplitInto`](./splitinto/) 方法中向 MBOX 文件填充数据后触发的事件。 |

## 示例

以下提供的代码旨在使用 MboxStorageReader 类处理存储在 MBOX 文件中的电子邮件消息。

[C#]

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

[Visual Basic]

```csharp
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

### 另请参见

* namespace [Aspose.Email.Storage.Mbox](../../aspose.email.storage.mbox/)
* assembly [Aspose.Email](../../)


