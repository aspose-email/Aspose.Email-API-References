---
title: "Aspose::Email::Mapi::MapiMessage 类"
linktitle: "MapiMessage"
articleTitle: "MapiMessage"
second_title: "Aspose.Email for C++"
description: "表示可解析的 Outlook Message 格式文档。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapimessage/
---

## MapiMessage class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

表示可解析的 Outlook Message 格式文档。

MapiMessage 类的实例用于表示由 MapiMessageReader 类解析的 Microsoft Outlook Message 文档文件。要访问电子邮件的发件人、收件人和内容，请使用 MapiMessage 类的相关属性。

以下示例演示如何读取 Outlook Message 文件。

```csharp
 //打开 Outlook Message 文件
 MapiMessage msg = MapiMessage.Load(@"c:\outlookmessage.msg");
 
//读取主题
Console.WriteLine("Subject:" + msg.Subject);
 
//发件人名称
Console.WriteLine("From:" + msg.SenderName);
 
//消息正文
Console.WriteLine("Body:" + msg.Body);
 
//附件
foreach(MapiAttachment att in msg.Attachments)
{
    Console.WriteLine("Attachment Name:"+att.FileName);
    att.Save(att.FileName);
}
```

```vb
'Open Outlook Message files
Dim msg As MapiMessage = MapiMessage.Load("c:\outlookmessage.msg")
 
'read subject
Console.WriteLine("Subject:" + msg.Subject)
 
'sender name
Console.WriteLine("From:" + msg.SenderName)
 
'message body
Console.WriteLine("Body:" + msg.Body)
 
'Attachments
For Each att As MapiAttachment In msg.Attachments
    Console.WriteLine("Attachment Name:" + att.FileName)
    att.Save(att.FileName)
Next
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiMessage (7 overloads)](./mapimessage/) | 初始化 MapiMessage 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddCustomProperty (2 overloads)](./addcustomproperty/) | 添加自定义属性。 |
| [AddEmbeddedImageToRtfBody](./addembeddedimagetortfbody/) | 将表示嵌入图像的字符串数据添加到 rtf 正文中。 |
| [ChangeMessageClass](./changemessageclass/) | 将消息类型更改为指定的值。 |
| [CheckBounced](./checkbounced/) | 检查此消息是否可以视为退回消息。 |
| [Clone](./clone/) | 创建一个新对象，该对象是当前实例的副本。 |
| [ConvertToMapiMessage](./converttomapimessage/) | 将项目转换为 MapiMessage。设置 MessageClass、Subject、Mileage 和 Billing。 |
| [ConvertToUnicode](./converttounicode/) | 将 ASCII 消息转换为 Unicode。 |
| [CovertToUnicode](./coverttounicode/) |  |
| [DestroyAttachments](./destroyattachments/) | 销毁指定 Outlook 消息文件中的附件。DestroyAttachments 将忽略附件解析。 |
| [FromMailMessage (4 overloads)](./frommailmessage/) | 从 MailMessage 创建 MapiMessage 的实例。 |
| [FromObjectData](./fromobjectdata/) | 根据对象数据创建 MapiMessage。 |
| [FromProperties (2 overloads)](./fromproperties/) | 从 Mapi 属性集合创建 MapiMessage 的实例。 |
| [FromStreamInternal](./fromstreaminternal/) |  |
| [get_ClientSubmitTime](./get_clientsubmittime/) | 获取消息发送者提交消息的日期和时间。 |
| [get_ConversationTopic](./get_conversationtopic/) | 获取对话线程中第一条消息的主题。 |
| [get_DeliveryTime](./get_deliverytime/) | 获取消息投递的日期和时间。 |
| [get_DisplayBcc](./get_displaybcc/) | 获取盲目抄送 (BCC) 消息收件人的显示名称列表，使用分号 (;) 分隔。 |
| [get_DisplayCc](./get_displaycc/) | 获取抄送 (CC) 消息收件人的显示名称列表，使用分号 (;) 分隔。 |
| [get_DisplayName](./get_displayname/) | 获取消息的显示名称。 |
| [get_DisplayNamePrefix](./get_displaynameprefix/) | 获取显示名称的前缀。 |
| [get_DisplayTo](./get_displayto/) | 获取主要 (To) 消息收件人的显示名称列表，使用分号 (;) 分隔。 |
| [get_Flags](./get_flags/) | 获取消息标志。 |
| [get_Headers](./get_headers/) | 获取传输消息头部 |
| [get_InternetMessageId](./get_internetmessageid/) | 获取消息的 ID。 |
| [get_IsEncrypted](./get_isencrypted/) | 获取指示消息是否已加密的值。 |
| [get_IsSigned](./get_issigned/) | 获取指示消息是否已签名的值。 |
| [get_IsTemplate](./get_istemplate/) | 确定该消息是否为 Outlook 模板 (.oft)。 |
| [get_MessageFormat](./get_messageformat/) | 获取 Outlook 消息格式。 |
| [get_NormalizedSubject](./get_normalizedsubject/) | 获取消息的规范化主题。 |
| [get_ReadReceiptRequested](./get_readreceiptrequested/) | 获取指示是否请求已读回执的值。 |
| [get_ReplyTo](./get_replyto/) | 获取回复收件人名称。 |
| [get_SenderAddressType](./get_senderaddresstype/) | 获取消息发送者的电子邮件地址类型。 |
| [get_SenderEmailAddress](./get_senderemailaddress/) | 获取消息发送者的电子邮件地址。 |
| [get_SenderName](./get_sendername/) | 获取消息发送者的显示名称。 |
| [get_SenderSmtpAddress](./get_sendersmtpaddress/) | 获取消息发送者的电子邮件地址。 |
| [get_SentRepresentingAddressType](./get_sentrepresentingaddresstype/) | 获取由发送者代表的消息用户的地址类型。 |
| [get_SentRepresentingEmailAddress](./get_sentrepresentingemailaddress/) | 获取由发送者代表的消息用户的电子邮件地址。 |
| [get_SentRepresentingName](./get_sentrepresentingname/) | 获取由发送者代表的消息用户的显示名称。 |
| [get_SentRepresentingSmtpAddress](./get_sentrepresentingsmtpaddress/) | 获取由发送者代表的消息用户的电子邮件地址。 |
| [get_TransportMessageHeaders](./get_transportmessageheaders/) | 获取特定传输的消息信封信息。 |
| [GetAddressType](./getaddresstype/) |  |
| [GetBlankMapiMessage](./getblankmapimessage/) |  |
| [GetCustomProperties](./getcustomproperties/) | 获取自定义 MapiProperties 的集合。 |
| [GetSize](./getsize/) | 获取消息属性值的总大小。 |
| [ImportCalendarToMapiMessage (2 overloads)](./importcalendartomapimessage/) | 将 iCalendar 导入到 MapiMessage。 |
| [IsMsgFormat (2 overloads)](./ismsgformat/) | 确定指定的流是否为 MSG 格式。 |
| [Load (4 overloads)](./load/) | 从流加载消息。 |
| [LoadFromTnef (2 overloads)](./loadfromtnef/) | 从传输中立封装格式 (TNEF) 数据结构加载消息 |
| [LoadInternal](./loadinternal/) | 使用附加选项从流加载消息。注意！！！如果您不需要为 Dynabic.Metered 增加客户消费额度，请调用此方法。 |
| [MakeTemplate](./maketemplate/) |  |
| [OnConversionProgress](./onconversionprogress/) |  |
| [RemoveAttachments](./removeattachments/) | 删除指定 Outlook 消息文件中的所有附件。 |
| [Save (4 overloads)](./save/) | 保存为 Msg 到指定的流。 |
| [SaveAsTemplate (2 overloads)](./saveastemplate/) | 保存为 Outlook 文件模板（OFT 格式）到指定的流。 |
| [SaveAsTnef (2 overloads)](./saveastnef/) | 以 TNEF 格式保存消息。 |
| [set_ClientSubmitTime](./set_clientsubmittime/) | 设置消息发送者提交消息的日期和时间。 |
| [set_DeliveryTime](./set_deliverytime/) | 设置消息递送的日期和时间。 |
| [set_Headers](./set_headers/) | 获取传输消息头部 |
| [set_ReadReceiptRequested](./set_readreceiptrequested/) | 设置一个值，指示是否请求已读回执。 |
| [set_ReplyTo](./set_replyto/) | 设置回复收件人名称。 |
| [set_SenderEmailAddress](./set_senderemailaddress/) | 设置消息发送者的电子邮件地址。 |
| [set_SenderName](./set_sendername/) | 设置消息发送者的显示名称。 |
| [set_SenderSmtpAddress](./set_sendersmtpaddress/) | 设置消息发送者的电子邮件地址。 |
| [set_SentRepresentingEmailAddress](./set_sentrepresentingemailaddress/) | 设置由发送者代表的消息用户的电子邮件地址。 |
| [set_SentRepresentingName](./set_sentrepresentingname/) | 设置由发送者代表的消息用户的显示名称。 |
| [SetDateInHeaders](./setdateinheaders/) |  |
| [SetProperty (3 overloads)](./setproperty/) | 设置附件。 |
| [SetStringPropertyValue](./setstringpropertyvalue/) | 设置字符串属性值。 |
| [ToMailMessage](./tomailmessage/) | 从此 MapiMessage 创建 MailMessage 实例。 |
| [ToMapiMessageItem](./tomapimessageitem/) | 根据 MessageClass 将 MapiMessage 转换为 IMapiMessageItem 对象。 |
| [TrySetCodePageFromRtfBody](./trysetcodepagefromrtfbody/) | 尝试从 RTF 正文设置代码页。 |
| [ConversionProgressEvent](./conversionprogressevent/) | 用于通知用户转换/保存进度的事件。 |
| [emlBoundaries](./emlboundaries/) |  |

