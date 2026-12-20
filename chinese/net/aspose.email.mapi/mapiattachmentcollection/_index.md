---
title: "类 MapiAttachmentCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiAttachmentCollection 类。Outlook 项目的附件"
type: docs
weight: 16800
url: /zh/net/aspose.email.mapi/mapiattachmentcollection/
---
## MapiAttachmentCollection class

Outlook 项目的附件。

```csharp
public class MapiAttachmentCollection : List<MapiAttachment>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiAttachmentCollection](mapiattachmentcollection/#constructor)() | 初始化 `MapiAttachmentCollection` 类的新实例。 |
| [MapiAttachmentCollection](mapiattachmentcollection/#constructor_1)(MapiMessageItemBase) | 初始化属于指定项目的 `MapiAttachmentCollection` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_5)(MapiAttachment) | 将现有附件添加到集合的末尾。 |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_2)(string, byte[]) | 添加一个内容位于内存中的文件附件。 |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add)(string, MapiMessage) | 将消息作为嵌入式消息附加。 |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_1)(string, ReferenceAttachmentOptions) | 使用指定的名称和配置选项向集合添加引用附件。 |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_3)(string, Stream) | 添加一个内容从流读取的新附件。 |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_4)(string, Stream, bool) | 添加一个内容从流读取的新附件。 |
| [AddFile](../../aspose.email.mapi/mapiattachmentcollection/addfile/#addfile)(string) | 添加一个从文件读取内容的新附件。文件名用作附件的显示名称。 |
| [AddFile](../../aspose.email.mapi/mapiattachmentcollection/addfile/#addfile_1)(string, string) | 添加一个从文件读取内容的新附件。 |
| [Insert](../../aspose.email.mapi/mapiattachmentcollection/insert/#insert)(int, MapiAttachment) | 在指定位置插入附件。 |
| [Insert](../../aspose.email.mapi/mapiattachmentcollection/insert/#insert_2)(int, string, MapiMessage) | 在指定位置将消息作为嵌入式附件插入。 |
| [Remove](../../aspose.email.mapi/mapiattachmentcollection/remove/#remove)(MapiAttachment) | 从集合中移除首次出现的该附件。 |
| [RemoveAt](../../aspose.email.mapi/mapiattachmentcollection/removeat/#removeat)(int) | 移除指定位置的附件。 |
| [Replace](../../aspose.email.mapi/mapiattachmentcollection/replace/)(int, string, MapiMessage) | 用嵌入式消息替换指定位置的附件。 |

## 备注

由 [`Attachments`](../mapimessageitembase/attachments/) 返回。除了列表操作外，它还可以添加来自内存、流或磁盘的文件、嵌入式消息以及引用（云）附件。

## 示例

此示例附加一个来自磁盘的文件、一个来自内存的文件以及另一条消息。

[C#]

```csharp
using (var msg = new MapiMessage("from@domain.com", "to@domain.com", "Report", "See the attachments."))
{
    // 保存消息时读取文件
    msg.Attachments.AddFile("report.pdf");

    msg.Attachments.Add("notes.txt", Encoding.UTF8.GetBytes("Notes for the report"));

    var original = MapiMessage.Load("original.msg");
    msg.Attachments.Add("Original message", original);

    msg.Save("report.msg");
}
```

[Visual Basic]

```csharp
Using msg = New MapiMessage("from@domain.com", "to@domain.com", "Report", "See the attachments.")
    ' the file is read when the message is saved
    msg.Attachments.AddFile("report.pdf")

    msg.Attachments.Add("notes.txt", Encoding.UTF8.GetBytes("Notes for the report"))

    Dim original = MapiMessage.Load("original.msg")
    msg.Attachments.Add("Original message", original)

    msg.Save("report.msg")
End Using
```

### 另请参见

* class [MapiAttachment](../mapiattachment/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


