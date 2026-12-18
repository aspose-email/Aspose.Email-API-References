---
title: "Aspose::Email::Mapi::MapiAttachment 类"
linktitle: "MapiAttachment"
articleTitle: "MapiAttachment"
second_title: "Aspose.Email for C++"
description: "表示消息附件。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapiattachment/
---

## MapiAttachment class

**Inherits:** Aspose::Email::Mapi::MapiPropertyContainer

表示消息附件。

此类封装了附件，提供访问和操作其属性的方法。

此代码示例从文件加载消息并遍历每个附件。如果附件是内联的，则打印其显示名称。如果不是，则检查附件是否为嵌入的消息。如果是，则将附件保存到内存流。如果不是，则保存到指定路径。

```csharp
// 从指定文件加载 MAPI 消息
var msg = MapiMessage.Load("source.msg");
 
// 遍历 MAPI 消息中的每个附件
foreach (var mapiAttachment in msg.Attachments)
{
 // 检查附件是否为内联
 if (mapiAttachment.IsInline)
    {
 // 如果是内联，打印其显示名称
        Console.WriteLine($"Inline: {mapiAttachment.DisplayName}");
    }
 else
    {
 // 如果不是内联
 // 检查附件是否包含嵌入的消息
 if (mapiAttachment.ObjectData != null && mapiAttachment.ObjectData.IsOutlookMessage)
        {
 // 如果它是嵌入的消息
 // 将附件保存到内存流
 using (MemoryStream ms = new MemoryStream())
            {
                mapiAttachment.Save(ms);
                ms.Position = 0;
 // 从内存流加载嵌入的消息
                var embeddedMessage = MapiMessage.Load(ms);
            }
        }
 else
        {
 // 如果它不是嵌入的消息
 // 将附件保存到指定路径
            mapiAttachment.Save(Path.Combine(path, mapiAttachment.LongFileName));
        }
    }
}
```

```vb
' Load the MAPI message from the specified file
Dim msg = MapiMessage.Load("source.msg")
 
' Iterate over each attachment in the MAPI message
For Each mapiAttachment In msg.Attachments
 ' Check if the attachment is inline
    If mapiAttachment.IsInline Then
        ' If inline, print its display name
        Console.WriteLine($"Inline: {mapiAttachment.DisplayName}")
    Else
 ' If not inline
        ' Check if the attachment contains an embedded message
        If mapiAttachment.ObjectData IsNot Nothing AndAlso mapiAttachment.ObjectData.IsOutlookMessage Then
 ' If it's an embedded message
 ' Save the attachment to a memory stream
            Using ms As New MemoryStream()
                mapiAttachment.Save(ms)
                ms.Position = 0
                ' Load the embedded message from the memory stream
                Dim embeddedMessage = MapiMessage.Load(ms)
 End Using
        Else
 ' If it's not an embedded message
 ' Save the attachment to the specified path
            mapiAttachment.Save(Path.Combine(path, mapiAttachment.LongFileName))
        End If
    End If
Next
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiAttachment (8 overloads)](./mapiattachment/) | 初始化 MapiAttachment 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](./clone/) |  |
| [CreateMapiNode](./createmapinode/) | 创建 MAPI 节点。 |
| [get_BinaryData](./get_binarydata/) | 获取二进制附件数据。 |
| [get_Content](./get_content/) | 获取内容。 |
| [get_ContentId](./get_contentid/) |  |
| [get_DisplayName](./get_displayname/) | 获取附件中 OLE 对象的显示名称。 |
| [get_Extension](./get_extension/) | 获取指示附件文档类型的文件扩展名。 |
| [get_FileName](./get_filename/) | 获取附件的基本文件名和扩展名（不包括路径）。 |
| [get_Hidden](./get_hidden/) |  |
| [get_IsInline](./get_isinline/) | 获取一个值，指示附件是内联还是普通。如果是内联则返回 true，否则返回 false。 |
| [get_IsReference](./get_isreference/) | 获取一个值，指示附件是作为引用存储而不是嵌入在电子邮件中。 |
| [get_ItemId](./get_itemid/) | 项目 ID，供服务器使用。 |
| [get_LongFileName](./get_longfilename/) | 获取附件的完整文件名和扩展名（不包括路径）。 |
| [get_MimeTag](./get_mimetag/) | 获取关于多用途互联网邮件扩展（MIME）附件的格式信息。 |
| [get_NamedProperties](./get_namedproperties/) | 获取消息的命名属性。 |
| [get_ObjectData](./get_objectdata/) | 获取通常通过 OLE IStorage 接口访问的附件对象。 |
| [get_PropertyStream](./get_propertystream/) | 获取属性流。 |
| [get_SubStorages](./get_substorages/) | 获取子存储。 |
| [GetProperty](./getproperty/) | 通过属性描述符获取 MAPI 属性。 |
| [GetSize](./getsize/) | 获取附件的大小。包括附件上所有属性大小的字节总和。PR_ATTACH_SIZE 属性中包含的总和包括 PR_ATTACH_DATA_BIN 或 PR_ATTACH_DATA_OBJ 属性的大小。 |
| [LoadFromTnef (2 overloads)](./loadfromtnef/) | 从包含 TNEF 内容的流加载 MapiAttachment。 |
| [RemoveProperty](./removeproperty/) | 提供从所有集合中正确移除属性的功能。 |
| [Save (2 overloads)](./save/) | 保存附件内容。 |
| [SaveInternal](./saveinternal/) | 保存附件内容。 |
| [SaveToTnef (2 overloads)](./savetotnef/) | 将附件保存为 TNEF 内容。 |
| [SaveToTnefInternal](./savetotnefinternal/) |  |
| [set_BinaryData](./set_binarydata/) | 设置二进制附件数据。 |
| [set_DisplayName](./set_displayname/) | 获取附件中 OLE 对象的显示名称。 |
| [set_ItemId](./set_itemid/) | 项目 ID，供服务器使用。 |
| [SetNamedPropertyMapping](./setnamedpropertymapping/) | 设置命名属性映射。 |
| [SetOwner](./setowner/) | 设置所有者。 |
| [SetProperty (2 overloads)](./setproperty/) | 设置属性。 |
| [ToMapiMessage](./tomapimessage/) |  |
| [ToMemoryStream](./tomemorystream/) |  |
| [TryGetNamedProperty](./trygetnamedproperty/) | 如果 MapiNamedPropertyMappingStorage 可用，则初始化并返回 MapiNamedProperty，否则返回 null。 |
| [Aspose::Email::Clients::Graph::GraphClientV1](./asposeemailclientsgraphgraphclientv1/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::CreateAttachmentCommand](./asposeemailclientsgraphv1commandscreateattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::CreateTaskAttachmentCommand](./asposeemailclientsgraphv1commandscreatetaskattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::GetAttachmentCommand](./asposeemailclientsgraphv1commandsgetattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::GetTaskAttachmentCommand](./asposeemailclientsgraphv1commandsgettaskattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::ListAttachmentsCommand](./asposeemailclientsgraphv1commandslistattachmentscommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::ListTaskAttachmentsCommand](./asposeemailclientsgraphv1commandslisttaskattachmentscommand/) |  |
| [namedPropertyMappingStorage](./namedpropertymappingstorage/) | 已命名属性映射存储。 |

