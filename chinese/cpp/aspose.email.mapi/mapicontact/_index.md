---
title: "Aspose::Email::Mapi::MapiContact 类"
linktitle: "MapiContact"
articleTitle: "MapiContact"
second_title: "Aspose.Email for C++"
description: "表示一个 MAPI 联系人项。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapicontact/
---

## MapiContact class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

表示一个 MAPI 联系人项。

此类用作 MapiMessage 的包装器，以简化从 MAPI 属性处理联系人信息的过程。它提供了更直观的接口来访问和操作 MAPI 消息中的联系人数据。

以下示例演示如何从 MapiMessage 获取 MapiContact 对象。

```csharp
var msg = MapiMessage.Load("contact.msg");
 
// 检查加载的消息是否为受支持的联系人类型
if (msg.SupportedType == MapiItemType.Contact)
{
 // 将 MAPI 消息转换为 MapiContact 对象
    var mapiContact = (MapiContact)msg.ToMapiMessageItem();
 
 // 显示一些联系人信息
    Console.WriteLine(mapiContact.NameInfo.DisplayName);
    Console.WriteLine(mapiContact.ElectronicAddresses.Email1.EmailAddress);
}
```

```vb
Dim msg = MapiMessage.Load("contact.msg")
 
' Check if the loaded message is a supported contact type
If msg.SupportedType = MapiItemType.Contact Then
    ' Convert the MAPI message to a MapiContact object
    Dim mapiContact = DirectCast(msg.ToMapiMessageItem(), MapiContact)
 
 ' Display some contact info
    Console.WriteLine(mapiContact.NameInfo.DisplayName)
    Console.WriteLine(mapiContact.ElectronicAddresses.Email1.EmailAddress)
End If
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiContact (6 overloads)](./mapicontact/) | 初始化 MapiContact 类的新实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | 将联系人对象转换为 MAPI 消息 |
| [FromVCard (6 overloads)](./fromvcard/) | 从包含 vCard 的指定流读取 MapiContact。支持的 vCard 版本为 2.1 和 3.0 |
| [get_Attachments](./get_attachments/) | 获取联系人中的附件。 |
| [get_ElectronicAddresses](./get_electronicaddresses/) | 为最多三个不同的电子邮件地址和三个不同的传真地址指定属性 |
| [get_Events](./get_events/) | 指定与联系人关联的事件 |
| [get_GoogleId](./get_googleid/) | 用于仅指定联系人 GmailClient 的服务器 URI |
| [get_NameInfo](./get_nameinfo/) | 这些属性用于指定联系人所代表的人的姓名 |
| [get_OtherFields](./get_otherfields/) | 指定联系人的其他字段。 |
| [get_PersonalInfo](./get_personalinfo/) | 指定其他附加的联系信息 |
| [get_Photo](./get_photo/) | 包含联系人照片 MapiContactPhoto。 |
| [get_PhysicalAddresses](./get_physicaladdresses/) | 指定三个实际地址：家庭地址、工作地址和其他地址。可以将其中一个地址标记为邮寄地址。 |
| [get_PidTagUrlName](./get_pidtagurlname/) | 用于仅指定联系人 WebDav 的服务器 URI |
| [get_ProfessionalInfo](./get_professionalinfo/) | 属性用于存储联系人所代表的人的专业详细信息 |
| [get_Telephones](./get_telephones/) | 为联系人指定电话号码 |
| [GetUnderlyingMessage](./getunderlyingmessage/) | 检索底层的 MapiMessage 对象。 |
| [Save (6 overloads)](./save/) | 将此 MapiContact 以 vCard 格式保存到给定的流中。支持的 vCard 版本为 2.1 |
| [set_ElectronicAddresses](./set_electronicaddresses/) | 为最多三个不同的电子邮件地址和三个不同的传真地址指定属性 |
| [set_Events](./set_events/) | 指定与联系人关联的事件 |
| [set_GoogleId](./set_googleid/) | 用于仅指定联系人 GmailClient 的服务器 URI |
| [set_NameInfo](./set_nameinfo/) | 这些属性用于指定联系人所代表的人的姓名 |
| [set_OtherFields](./set_otherfields/) | 指定联系人的其他字段。 |
| [set_PersonalInfo](./set_personalinfo/) | 指定其他附加的联系信息 |
| [set_Photo](./set_photo/) | 包含联系人照片 MapiContactPhoto。 |
| [set_PhysicalAddresses](./set_physicaladdresses/) | 指定三个实际地址：家庭地址、工作地址和其他地址。可以将其中一个地址标记为邮寄地址。 |
| [set_PidTagUrlName](./set_pidtagurlname/) | 用于仅指定联系人 WebDav 的服务器 URI |
| [set_ProfessionalInfo](./set_professionalinfo/) | 属性用于存储联系人所代表的人的专业详细信息 |
| [set_Telephones](./set_telephones/) | 为联系人指定电话号码 |
| [SetBodyContent](./setbodycontent/) | 设置正文的内容。 |
| [ContactClass](./contactclass/) | 表示消息类。 |

