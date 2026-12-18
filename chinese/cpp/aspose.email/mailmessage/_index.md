---
title: "Aspose::Email::MailMessage 类"
linktitle: "邮件消息"
articleTitle: "邮件消息"
second_title: "Aspose.Email for C++"
description: "提供在自定义样式下处理超链接渲染的可能性。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/mailmessage/
---

## MailMessage class

**Inherits:** Aspose::Email::IPreferredTextEncodingProvider, Aspose::Email::IMessage

提供在自定义样式下处理超链接渲染的可能性。

表示一封电子邮件。它允许访问邮件属性，例如主题、正文、发件人和收件人地址等。它还可以通过支持的邮件协议发送和投递。

以下示例展示了如何创建新的电子邮件并使用 SaveOptions 保存。

```csharp
var message = new MailMessage
{
 // 设置邮件的主题、HTML 正文和发件人信息
    Subject = "New message created by Aspose.Email for .NET",
    HtmlBody = "<b>This line is in bold.</b> <br/> <br/>" +
 "<font color=blue>This line is in blue color</font>",
    From = new MailAddress("from@domain.com", "Sender Name", false)
};
 
// 添加 TO 收件人和 CC 收件人
message.To.Add(new MailAddress("to1@domain.com", "Recipient 1", false));
message.To.Add(new MailAddress("to2@domain.com", "Recipient 2", false));
message.CC.Add(new MailAddress("cc1@domain.com", "Recipient 3", false));
message.CC.Add(new MailAddress("cc2@domain.com", "Recipient 4", false));
 
// 将邮件保存为 EML、EMLX、MSG 和 MHTML 格式
message.Save("CreateNewMailMessage_out.eml", SaveOptions.DefaultEml);
message.Save("CreateNewMailMessage_out.emlx", SaveOptions.CreateSaveOptions(MailMessageSaveType.EmlxFormat));
message.Save("CreateNewMailMessage_out.msg", SaveOptions.DefaultMsgUnicode);
message.Save("CreateNewMailMessage_out.mhtml", SaveOptions.DefaultMhtml);
```

```vb
' Create a new instance of MailMessage class
Dim message As MailMessage = New MailMessage()
 
' Set subject of the message, Html body and sender information
message.Subject = "New message created by Aspose.Email for .NET"
message.HtmlBody = "<b>This line is in bold.</b> <br/> <br/>" & "<font color=blue>This line is in blue color</font>"
message.From = New MailAddress("from@domain.com", "Sender Name", False)
 
' Add TO recipients and Add CC recipients
message.[To].Add(New MailAddress("to1@domain.com", "Recipient 1", False))
message.[To].Add(New MailAddress("to2@domain.com", "Recipient 2", False))
message.CC.Add(New MailAddress("cc1@domain.com", "Recipient 3", False))
message.CC.Add(New MailAddress("cc2@domain.com", "Recipient 4", False))
 
' Save message in EML, EMLX, MSG and MHTML formats
message.Save("CreateNewMailMessage_out.eml", SaveOptions.DefaultEml)
message.Save("CreateNewMailMessage_out.emlx", SaveOptions.CreateSaveOptions(MailMessageSaveType.EmlxFormat))
message.Save("CreateNewMailMessage_out.msg", SaveOptions.DefaultMsgUnicode)
message.Save("CreateNewMailMessage_out.mhtml", SaveOptions.DefaultMhtml)
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailMessage (5 overloads)](./mailmessage/) | 初始化 MailMessage 类的新实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddAlternateView](./addalternateview/) | 向邮件添加备用视图 |
| [AddAttachment](./addattachment/) | 向邮件添加附件 |
| [BuildDeliveryStatusNotificationString](./builddeliverystatusnotificationstring/) |  |
| [CheckBounced](./checkbounced/) | 检查此消息是否可以视为退回消息。 |
| [Clone](./clone/) | 克隆此实例 |
| [CreateContentData](./createcontentdata/) |  |
| [CreateDKIMContentData](./createdkimcontentdata/) |  |
| [CreateReadReceipt](./createreadreceipt/) | 创建已读回执。 |
| [Dispose (2 overloads)](./dispose/) | 释放 MailMessage 使用的所有资源 |
| [Equals](./equals/) | 确定指定的 Object 是否等于当前的 Object。 |
| [ForceTextContentType](./forcetextcontenttype/) |  |
| [get_AlternateViews](./get_alternateviews/) | 获取邮件的备用视图集合 |
| [get_Attachments](./get_attachments/) | 获取邮件的附件集合 |
| [get_Bcc](./get_bcc/) | 获取包含邮件 BCC 收件人的地址集合 |
| [get_Body](./get_body/) | 获取邮件正文的纯文本表示。如果消息中存在 text/plain 部分，属性返回其文本数据。否则，属性返回 HtmlBody 属性的文本内容，且不包含 HTML 标记。 |
| [get_BodyEncoding](./get_bodyencoding/) | 获取正文的编码 |
| [get_BodyType](./get_bodytype/) | 获取正文的类型。 |
| [get_Categories](./get_categories/) | 获取 Exchange 消息类别 |
| [get_CC](./get_cc/) | 获取包含 CC 收件人的地址集合 |
| [get_Date](./get_date/) | 获取消息的日期 |
| [get_DeliveryNotificationOptions](./get_deliverynotificationoptions/) | 获取投递通知 |
| [get_Epilogue](./get_epilogue/) | 获取尾部文本。它位于最后一个边界之后。 |
| [get_ExtendedProperties](./get_extendedproperties/) | 获取消息的扩展属性。 |
| [get_From](./get_from/) | 获取发件人地址 |
| [get_Headers](./get_headers/) | 获取消息的标头集合 |
| [get_HtmlBody](./get_htmlbody/) | 获取 HTML 正文 |
| [get_IsBodyHtml](./get_isbodyhtml/) | 获取指示消息正文是否为 HTML 的值 |
| [get_IsDraft](./get_isdraft/) | 获取指示消息是否已发送的值。 |
| [get_IsEmpty](./get_isempty/) |  |
| [get_IsEncrypted](./get_isencrypted/) | 获取指示消息是否已加密的值。 |
| [get_IsRead](./get_isread/) |  |
| [get_IsReadOnly](./get_isreadonly/) | 获取指示消息是否只读的值 |
| [get_IsSigned](./get_issigned/) | 获取指示消息是否已签名的值。 |
| [get_ItemId](./get_itemid/) | 表示邮箱中邮件的标识信息。 |
| [get_LinkedResources](./get_linkedresources/) | 获取消息的链接资源集合 |
| [get_ListUnsubscribe](./get_listunsubscribe/) | List-Unsubscribe 字段描述了用于直接退订用户（将其从列表中移除）的命令（最好使用邮件）。欲了解更多详情，请参阅 https://tools.ietf.org/html/rfc2369 |
| [get_Message](./get_message/) |  |
| [get_MessageId](./get_messageid/) | 获取消息 ID |
| [get_OriginalIsTnef](./get_originalistnef/) | 获取指示原始 EML 消息是否为 TNEF 格式的值。 |
| [get_Preamble](./get_preamble/) | 获取前言文本。它位于第一个边界之前，通常包含给非 MIME 兼容阅读器的说明性注释。 |
| [get_PreferredTextEncoding](./get_preferredtextencoding/) | 获取所有文本属性的首选编码 |
| [get_PreserveTnefAttachment](./get_preservetnefattachment/) | 控制 TNEF 附件的加载/保存行为 |
| [get_Priority](./get_priority/) | 获取消息的优先级 |
| [get_ReadReceiptRequested](./get_readreceiptrequested/) |  |
| [get_ReadReceiptTo](./get_readreceiptto/) | 获取已读回执地址。 |
| [get_ReplyToList](./get_replytolist/) | 获取邮件消息的回复地址列表 |
| [get_ReversePath](./get_reversepath/) | 获取 ReversePath 地址 |
| [get_Sender](./get_sender/) | 获取发件人地址 |
| [get_Sensitivity](./get_sensitivity/) | 获取消息的敏感度 |
| [get_Subject](./get_subject/) | 获取主题行 |
| [get_SubjectEncoding](./get_subjectencoding/) | 获取主题的编码 |
| [get_SuppressBcc](./get_suppressbcc/) | 指示在 MIME 中是否抑制 Bcc 标头。 |
| [get_TimeZoneOffset](./get_timezoneoffset/) | 获取消息日期的协调世界时 (UTC) 偏移量。此属性定义本地时间与 UTC 之间的时区差异。 |
| [get_TnefAttachment](./get_tnefattachment/) | 获取 tnef 附件。 |
| [get_To](./get_to/) | 获取包含消息收件人的地址集合。 |
| [get_VentLicense](./get_ventlicense/) | 这会存储风险许可状态，而不是使用两个明显的字段，例如水印的字符串值和指示许可证是否已设置的值。 |
| [get_XMailer](./get_xmailer/) | 获取创建电子邮件的 X-Mailer 软件。 |
| [GetAlternateViewContent](./getalternateviewcontent/) | 从指定的 AlternateView 获取内容字符串。 |
| [GetEmlStream](./getemlstream/) |  |
| [GetHashCode](./gethashcode/) | 返回对象的哈希码。 |
| [GetHeadersAsString](./getheadersasstring/) |  |
| [GetHtmlBodyText (2 overloads)](./gethtmlbodytext/) | 获取消息的 HTML 正文作为纯文本。此方法解析 HtmlBody 属性并返回忽略 HTML 标记的纯文本内容。 |
| [GetHtmlView](./gethtmlview/) |  |
| [GetLinkedResourceCount](./getlinkedresourcecount/) | 获取消息链接资源和备用视图链接资源的计数。 |
| [GetTextPlainView](./gettextplainview/) |  |
| [Import](./import/) | 使用序列化目标对象所需的数据填充 T:System::Runtime::Serialization::SerializationInfo。 |
| [ImportHeaders (2 overloads)](./importheaders/) |  |
| [ListAttachmentBase](./listattachmentbase/) |  |
| [Load (4 overloads)](./load/) | 从流加载消息 |
| [LoadInternal (2 overloads)](./loadinternal/) | 从流加载消息。注意！！！如果您不需要为 Dynabic.Metered 增加客户消耗积分，请调用此方法。 |
| [LoadMessageStructure](./loadmessagestructure/) | 加载消息结构以及搜索文本正文和 HTML 正文部分的索引。 |
| [OnConversionProgress](./onconversionprogress/) |  |
| [RecomposeTnefContent](./recomposetnefcontent/) | 组成 TNEF 内容。注意，如果消息最初包含 TNEF 且在未使用 FileCompatibilityMode.PreserveTnefAttachments 标志加载时，tnef 附件会被组成。也就是说，此方法不会将常规消息创建为 tnef 消息。 |
| [Replace](./replace/) |  |
| [Save (4 overloads)](./save/) | 将消息保存为流 |
| [Send](./send/) |  |
| [set_Bcc](./set_bcc/) | 设置包含消息 BCC 收件人的地址集合。 |
| [set_Body](./set_body/) | 设置消息正文的纯文本表示。如果消息中存在 text/plain 部分，属性返回其文本数据。否则，属性返回 HtmlBody 属性的文本内容且不含 HTML 标记。 |
| [set_BodyEncoding](./set_bodyencoding/) | 设置正文的编码 |
| [set_Categories](./set_categories/) | 设置 Exchange 消息类别 |
| [set_CC](./set_cc/) | 设置包含 CC 收件人的地址集合。 |
| [set_Date](./set_date/) | 设置消息的日期。 |
| [set_DeliveryNotificationOptions](./set_deliverynotificationoptions/) | 设置投递通知。 |
| [set_Epilogue](./set_epilogue/) | 设置尾声文本。它位于最后一个边界之后。 |
| [set_From (2 overloads)](./set_from/) | 设置发件人地址。 |
| [set_HtmlBody](./set_htmlbody/) | 设置 HTML 正文。 |
| [set_IsBodyHtml](./set_isbodyhtml/) | 设置指示消息正文是否为 HTML 的值。 |
| [set_IsDraft](./set_isdraft/) | 设置指示消息是否已发送的值。 |
| [set_ItemId](./set_itemid/) | 表示邮箱中邮件的标识信息。 |
| [set_ListUnsubscribe](./set_listunsubscribe/) | List-Unsubscribe 字段描述了用于直接退订用户（将其从列表中移除）的命令（最好使用邮件）。欲了解更多详情，请参阅 https://tools.ietf.org/html/rfc2369 |
| [set_MessageId](./set_messageid/) | 设置消息 ID |
| [set_Preamble](./set_preamble/) | 设置前言文本。它位于第一个边界之前，通常包含对非 MIME 合规阅读器的说明性注释。 |
| [set_PreferredTextEncoding](./set_preferredtextencoding/) | 设置所有文本属性的首选编码 |
| [set_PreserveTnefAttachment](./set_preservetnefattachment/) | 控制 TNEF 附件的加载/保存行为 |
| [set_Priority](./set_priority/) | 设置消息的优先级 |
| [set_ReadReceiptRequested](./set_readreceiptrequested/) |  |
| [set_ReadReceiptTo (2 overloads)](./set_readreceiptto/) | 设置已读回执地址。 |
| [set_ReplyToList (3 overloads)](./set_replytolist/) |  |
| [set_ReversePath](./set_reversepath/) | 设置 ReversePath 地址 |
| [set_Sender (2 overloads)](./set_sender/) | 设置发件人地址 |
| [set_Sensitivity](./set_sensitivity/) | 设置消息的敏感度 |
| [set_Subject](./set_subject/) | 设置主题行 |
| [set_SubjectEncoding](./set_subjectencoding/) | 设置主题的编码 |
| [set_SuppressBcc](./set_suppressbcc/) | 指示在 MIME 中是否抑制 Bcc 标头。 |
| [set_TimeZoneOffset](./set_timezoneoffset/) | 设置消息日期的协调世界时 (UTC) 偏移量。此属性定义本地时间与 UTC 之间的时区差异。 |
| [set_TnefAttachment](./set_tnefattachment/) | 获取 tnef 附件。 |
| [set_To (3 overloads)](./set_to/) |  |
| [set_XMailer](./set_xmailer/) | 设置创建电子邮件的 X-Mailer 软件 |
| [SetContent](./setcontent/) |  |
| [SetHtmlBody (2 overloads)](./sethtmlbody/) | 设置 HTML 正文。 |
| [SetMessageId](./setmessageid/) |  |
| [SetVentureLicense](./setventurelicense/) | 所有 Aspose 产品都应实现此方法。该方法由 GroupDocs 产品调用，以指示 GroupDocs 本身是否已授权并指定自定义水印。当 GroupDocs 已授权时，即使 Aspose 产品未授权，此文档实例也应表现为已授权。 |
| [ToString](./tostring/) | 返回表示当前对象的字符串。 |
| [TryGetEncodingFromHtmlBody](./trygetencodingfromhtmlbody/) |  |
| [ValidateMessage (2 overloads)](./validatemessage/) | 验证 eml 消息是否符合 MIME 规范。 |
| [Aspose::Email::Clients::Google::Commands::MessageAPI::V1::GetMessageCommand](./asposeemailclientsgooglecommandsmessageapiv1getmessagecommand/) |  |
| [Aspose::Email::Clients::Graph::GraphClientV1](./asposeemailclientsgraphgraphclientv1/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::CreateMailMessageCommand](./asposeemailclientsgraphv1commandscreatemailmessagecommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::SendMailMessageCommand](./asposeemailclientsgraphv1commandssendmailmessagecommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::UpdateMailMessageCommand](./asposeemailclientsgraphv1commandsupdatemailmessagecommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::FetchMessageGrCommand](./asposeemailclientsimapcommandsfetchmessagegrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::FetchMessagesGrCommand](./asposeemailclientsimapcommandsfetchmessagesgrcommand/) |  |
| [Aspose::Email::Mapi::MailMessageInterpretor](./asposeemailmapimailmessageinterpretor/) |  |
| [Aspose::Email::Mapi::MapiMessage](./asposeemailmapimapimessage/) |  |
| [attachments](./attachments/) |  |
| [body](./body/) |  |
| [bodyEncoding](./bodyencoding/) |  |
| [bodyHtml](./bodyhtml/) |  |
| [boundaries](./boundaries/) |  |
| [ConversionProgressEvent](./conversionprogressevent/) | 用于通知用户转换/保存进度的事件。 |
| [deliveryStatusNotification](./deliverystatusnotification/) |  |
| [disposed](./disposed/) |  |
| [isBodyHtml](./isbodyhtml/) |  |
| [isProcessedByMboxrdStorageWriter](./isprocessedbymboxrdstoragewriter/) | 如果当前消息由 MboxrdStorageWriter 处理，则该属性为 true。参见 EMAILNET-38895 和 EMAILNET-39005。 |
| [linkedResources](./linkedresources/) |  |
| [message](./message/) |  |
| [views](./views/) |  |

