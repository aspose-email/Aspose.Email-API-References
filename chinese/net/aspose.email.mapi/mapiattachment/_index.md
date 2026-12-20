---
title: "类 MapiAttachment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiAttachment 类。表示 Outlook 项的附件。"
type: docs
weight: 16790
url: /zh/net/aspose.email.mapi/mapiattachment/
---
## MapiAttachment class

表示 Outlook 项目的附件。

```csharp
public class MapiAttachment : MapiPropertyContainer
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [BinaryData](../../aspose.email.mapi/mapiattachment/binarydata/) { get; set; } | 获取或设置文件附件的内容。 |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Content](../../aspose.email.mapi/mapiattachment/content/) { get; } | 获取附件的内容。 |
| [ContentLength](../../aspose.email.mapi/mapiattachment/contentlength/) { get; } | 获取附件内容的字节长度。 |
| [DisplayName](../../aspose.email.mapi/mapiattachment/displayname/) { get; set; } | 获取或设置向用户显示的附件名称。 |
| [Extension](../../aspose.email.mapi/mapiattachment/extension/) { get; } | 获取附件的文件扩展名，例如 `.docx`。 |
| [FileName](../../aspose.email.mapi/mapiattachment/filename/) { get; } | 获取附件的短（8.3）文件名，不含路径。使用 [`LongFileName`](./longfilename/) 获取完整名称。 |
| virtual [IsInline](../../aspose.email.mapi/mapiattachment/isinline/) { get; } | 获取一个值，指示附件是否显示在消息正文内部（例如内联图像），而不是作为普通附件。 |
| [IsReference](../../aspose.email.mapi/mapiattachment/isreference/) { get; } | 获取一个值，指示附件是作为引用存储，而不是嵌入在电子邮件中。 |
| virtual [ItemId](../../aspose.email.mapi/mapiattachment/itemid/) { get; } | 获取附件在邮件服务器上的标识符，适用于从服务器获取的附件；否则为 `null`。 |
| [LongFileName](../../aspose.email.mapi/mapiattachment/longfilename/) { get; } | 获取附件的完整文件名，不包含路径。 |
| [MimeTag](../../aspose.email.mapi/mapiattachment/mimetag/) { get; } | 获取附件的 MIME 内容类型，例如 `image/png`。 |
| [NamedProperties](../../aspose.email.mapi/mapiattachment/namedproperties/) { get; } | 获取附件的命名属性。 |
| [ObjectData](../../aspose.email.mapi/mapiattachment/objectdata/) { get; } | 获取附件的嵌入对象，例如附加的 Outlook 消息或 OLE 文档。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapiattachment/propertystream/) { get; } | 获取附件的属性流。 |
| [SubStorages](../../aspose.email.mapi/mapiattachment/substorages/) { get; } | 获取附件的子存储。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [LoadFromTnef](../../aspose.email.mapi/mapiattachment/loadfromtnef/#loadfromtnef)(Stream) | 从 TNEF 格式的流中加载附件。 |
| static [LoadFromTnef](../../aspose.email.mapi/mapiattachment/loadfromtnef/#loadfromtnef_1)(string) | 从 TNEF 格式的文件中加载附件。 |
| override [GetProperty](../../aspose.email.mapi/mapiattachment/getproperty/)(PropertyDescriptor) | 通过描述符获取附件的 MAPI 属性。 |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | 获取属性的布尔值。 |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | 获取属性的字节值。 |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | 获取属性的值，作为日期和时间。 |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | 获取属性的值，作为 32 位整数。 |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | 获取属性的值，作为 64 位整数。 |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | 获取属性的值，作为 16 位整数。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| [OpenRead](../../aspose.email.mapi/mapiattachment/openread/)() | 打开附件内容以供读取。 |
| [RemoveProperty](../../aspose.email.mapi/mapiattachment/removeproperty/)(long) | 从附件中移除属性，包括其命名属性映射。 |
| [Save](../../aspose.email.mapi/mapiattachment/save/#save)(Stream) | 将附件内容保存到流中。嵌入的消息以 MSG 格式保存。 |
| [Save](../../aspose.email.mapi/mapiattachment/save/#save_1)(string) | 将附件内容保存到文件中。嵌入的消息以 MSG 格式保存。 |
| [SaveAsync](../../aspose.email.mapi/mapiattachment/saveasync/#saveasync)(Stream, CancellationToken) | 异步保存附件内容。 |
| [SaveAsync](../../aspose.email.mapi/mapiattachment/saveasync/#saveasync_1)(string, CancellationToken) | 异步保存附件内容。 |
| [SaveToTnef](../../aspose.email.mapi/mapiattachment/savetotnef/#savetotnef)(Stream) | 以 TNEF 格式将附件保存到流中。 |
| [SaveToTnef](../../aspose.email.mapi/mapiattachment/savetotnef/#savetotnef_1)(string) | 以 TNEF 格式将附件保存到文件中。 |
| [SaveToTnefAsync](../../aspose.email.mapi/mapiattachment/savetotnefasync/#savetotnefasync)(Stream, CancellationToken) | 异步将附件保存为 tnef 内容。 |
| [SaveToTnefAsync](../../aspose.email.mapi/mapiattachment/savetotnefasync/#savetotnefasync_1)(string, CancellationToken) | 异步将附件保存为 tnef 内容。 |
| override [SetProperty](../../aspose.email.mapi/mapiattachment/setproperty/#setproperty)(MapiProperty) | 向附件添加属性，或用相同标签的属性替换该属性。 |
| override [SetProperty](../../aspose.email.mapi/mapiattachment/setproperty/#setproperty_1)(PropertyDescriptor, object) | 设置附件的 MAPI 属性的值。 |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | 获取属性的字节值。 |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | 如果属性存在，获取属性的值，作为日期和时间。 |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | 如果属性存在，获取属性的值，作为 32 位整数。 |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | 如果属性存在，获取属性的值，作为 64 位整数。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | 如果属性存在，获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | 如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。 |

## 备注

附件可以是文件，其内容位于 [`BinaryData`](./binarydata/) 中，或者是嵌入对象，例如附加的 Outlook 消息，其内容位于 [`ObjectData`](./objectdata/) 中。和消息本身一样，附件是一组 MAPI 属性：对于没有专用成员的数据，请使用继承的属性方法。

通过 [`Attachments`](../mapimessageitembase/attachments/) 返回的 [`MapiAttachmentCollection`](../mapiattachmentcollection/) 添加附件。

## 示例

此示例保存消息的附件：嵌入的消息加载为 [`MapiMessage`](../mapimessage/)，其他任何附件均保存到文件。

[C#]

```csharp
var msg = MapiMessage.Load("source.msg");

foreach (MapiAttachment attachment in msg.Attachments)
{
    if (attachment.IsInline)
    {
        // 在消息正文中显示的图像或对象
        Console.WriteLine($"Inline: {attachment.DisplayName}");
    }
    else if (attachment.ObjectData != null && attachment.ObjectData.IsOutlookMessage)
    {
        // 已附加的 Outlook 邮件
        MapiMessage embedded = attachment.ObjectData.ToMapiMessage();
        Console.WriteLine($"Embedded message: {embedded.Subject}");
    }
    else
    {
        attachment.Save(Path.Combine("output", attachment.LongFileName));
    }
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("source.msg")

For Each attachment As MapiAttachment In msg.Attachments
    If attachment.IsInline Then
        ' an image or object shown in the message body
        Console.WriteLine($"Inline: {attachment.DisplayName}")
    ElseIf attachment.ObjectData IsNot Nothing AndAlso attachment.ObjectData.IsOutlookMessage Then
        ' an attached Outlook message
        Dim embedded As MapiMessage = attachment.ObjectData.ToMapiMessage()
        Console.WriteLine($"Embedded message: {embedded.Subject}")
    Else
        attachment.Save(Path.Combine("output", attachment.LongFileName))
    End If
Next
```

### 另请参见

* class [MapiPropertyContainer](../mapipropertycontainer/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


