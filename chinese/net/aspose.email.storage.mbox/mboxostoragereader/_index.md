---
title: "类 MboxoStorageReader"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Mbox.MboxoStorageReader 类。表示 mboxo 格式的存储读取器，此格式被 Eudora 使用。"
type: docs
weight: 19060
url: /zh/net/aspose.email.storage.mbox/mboxostoragereader/
---
## MboxoStorageReader class

表示 mboxo 格式存储读取器，该格式由 Eudora 使用。

```csharp
public sealed class MboxoStorageReader : MboxStorageReader
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MboxoStorageReader](mboxostoragereader/#constructor)(Stream, MboxLoadOptions) | 初始化 `MboxoStorageReader` 类的新实例。 |
| [MboxoStorageReader](mboxostoragereader/#constructor_1)(string, MboxLoadOptions) | 初始化 [`MboxrdStorageReader`](../mboxrdstoragereader/) 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BaseStream](../../aspose.email.storage.mbox/mboxstoragereader/basestream/) { get; } | 获取基础流。 |
| [CurrentDataSize](../../aspose.email.storage.mbox/mboxstoragereader/currentdatasize/) { get; } | 获取由 ReadNextMessage 方法读取的字节数。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email.storage.mbox/mboxstoragereader/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/)() | 公开枚举器，支持遍历存储中的消息。 |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/)(MailQuery) | 枚举与指定查询匹配的消息信息。 |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/)(int, int) | 枚举指定数量的消息信息条目，从给定索引开始。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)() | 公开枚举器，支持遍历存储中的消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(EmlLoadOptions) | 公开枚举器，支持遍历存储中的消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(MailQuery) | 枚举与指定查询匹配的邮件消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(EmlLoadOptions, MailQuery) | 使用提供的加载选项，枚举与指定查询匹配的邮件消息。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(int, int) | 枚举指定数量的邮件消息，从给定索引开始。 |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(EmlLoadOptions, int, int) | 使用提供的加载选项，枚举指定数量的邮件消息，从给定索引开始。 |
| [ExtractMessage](../../aspose.email.storage.mbox/mboxstoragereader/extractmessage/)(string, EmlLoadOptions) | 从 MBOX 获取消息。 |
| override [GetTotalItemsCount](../../aspose.email.storage.mbox/mboxostoragereader/gettotalitemscount/)() | 返回存储中的消息数量。 |
| override [NextMessage](../../aspose.email.storage.mbox/mboxostoragereader/nextmessage/)() | 获取下一条消息信息。 |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage)() | 从底层存储流读取下一条消息。 |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage_1)(EmlLoadOptions) | 从底层存储流读取下一条消息。 |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage_2)(out string) | 从底层存储流读取下一条消息。 |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage_3)(out string, EmlLoadOptions) | 从底层存储流读取下一条消息。 |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/)(long, string) | 将 mbox 存储拆分为更小的部分。 |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/)(long, string, string) |  |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/)(long, string, CancellationToken) | 将 mbox 存储拆分为更小的部分。 |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/)(long, string, string, CancellationToken) | 将 mbox 存储拆分为更小的部分。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [EmlCopied](../../aspose.email.storage.mbox/mboxstoragereader/emlcopied/) | 在 [`SplitInto`](../mboxstoragereader/splitinto/) 方法中成功复制 [`MailMessage`](../../aspose.email/mailmessage/) 对象后触发的事件。 |
| event [EmlCopying](../../aspose.email.storage.mbox/mboxstoragereader/emlcopying/) | 在 [`SplitInto`](../mboxstoragereader/splitinto/) 方法中复制 [`MailMessage`](../../aspose.email/mailmessage/) 对象之前触发的事件。 |
| event [MboxFileCreated](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilecreated/) | 在 [`SplitInto`](../mboxstoragereader/splitinto/) 方法期间创建新 MBOX 文件时触发的事件。 |
| event [MboxFileFilled](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilefilled/) | 在 [`SplitInto`](../mboxstoragereader/splitinto/) 方法中向 MBOX 文件填充数据后触发的事件。 |

### 另请参见

* class [MboxStorageReader](../mboxstoragereader/)
* namespace [Aspose.Email.Storage.Mbox](../../aspose.email.storage.mbox/)
* assembly [Aspose.Email](../../)


