---
title: "类 MailMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MailMessage 类。表示电子邮件消息及其标头、正文、附件和收件人。可以将其加载或保存为 EML、MSG、MHTML、HTML 等格式，并使用邮件客户端发送。"
type: docs
weight: 16610
url: /zh/net/aspose.email/mailmessage/
---
## MailMessage class

表示一封电子邮件：其标题、正文、附件和收件人。可以从 EML、MSG、MHTML、HTML 等格式加载或保存，并通过邮件客户端发送。

```csharp
public class MailMessage : IDisposable, IEnumerable<MailMessage>, IMessage, 
    IPreferredTextEncodingProvider
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailMessage](mailmessage/#constructor)() | 初始化 `MailMessage` 类的新实例：一个空消息。 |
| [MailMessage](mailmessage/#constructor_1)(MailAddress, MailAddress) | 使用发件人和收件人初始化 `MailMessage` 类的新实例。 |
| [MailMessage](mailmessage/#constructor_2)(string, string) | 使用发件人和收件人列表初始化 `MailMessage` 类的新实例。 |
| [MailMessage](mailmessage/#constructor_3)(string, string, string, string) | 使用发件人、收件人、主题和纯文本正文初始化 `MailMessage` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AlternateViews](../../aspose.email/mailmessage/alternateviews/) { get; } | 获取正文的备用视图：纯文本、HTML 和其他版本。 |
| virtual [Attachments](../../aspose.email/mailmessage/attachments/) { get; } | 获取消息的附件。 |
| virtual [Bcc](../../aspose.email/mailmessage/bcc/) { get; set; } | 获取或设置密送（BCC）收件人。 |
| virtual [Body](../../aspose.email/mailmessage/body/) { get; set; } | 获取或设置纯文本正文。当消息没有纯文本部分时，返回[`HtmlBody`](./htmlbody/) 的文本（不含 HTML 标记）。 |
| virtual [BodyEncoding](../../aspose.email/mailmessage/bodyencoding/) { get; set; } | 获取或设置正文的字符编码。 |
| [BodyType](../../aspose.email/mailmessage/bodytype/) { get; } | 获取正文的格式：纯文本、HTML 或 RTF。 |
| virtual [CC](../../aspose.email/mailmessage/cc/) { get; set; } | 获取或设置抄送（CC）收件人。 |
| virtual [Date](../../aspose.email/mailmessage/date/) { get; set; } | 获取或设置消息的日期和时间（`Date` 标头）。 |
| virtual [DeliveryNotificationOptions](../../aspose.email/mailmessage/deliverynotificationoptions/) { get; set; } | 获取或设置 SMTP 服务器向发件人发送投递状态通知的时间。 |
| [Epilogue](../../aspose.email/mailmessage/epilogue/) { get; set; } | 获取或设置消息最后一个 MIME 边界之后的文本。 |
| virtual [From](../../aspose.email/mailmessage/from/) { get; set; } | 获取或设置消息的作者（`From` 标头）。 |
| virtual [Headers](../../aspose.email/mailmessage/headers/) { get; } | 获取消息的标头。 |
| virtual [HtmlBody](../../aspose.email/mailmessage/htmlbody/) { get; set; } | 获取或设置 HTML 正文。 |
| virtual [IsBodyHtml](../../aspose.email/mailmessage/isbodyhtml/) { get; set; } | 获取或设置指示正文是否为 HTML 的值。 |
| virtual [IsDraft](../../aspose.email/mailmessage/isdraft/) { get; set; } | 获取或设置指示消息是否为未发送草稿（`X-Unsent` 标头）的值。 |
| virtual [IsEncrypted](../../aspose.email/mailmessage/isencrypted/) { get; } | 获取指示消息是否已加密（S/MIME）的值。 |
| virtual [IsReadOnly](../../aspose.email/mailmessage/isreadonly/) { get; } | 获取指示消息是否为只读（因为是已签名副本）的值。 |
| virtual [IsSigned](../../aspose.email/mailmessage/issigned/) { get; } | 获取指示消息是否已数字签名的值。 |
| virtual [ItemId](../../aspose.email/mailmessage/itemid/) { get; } | 获取消息在其所在邮箱中的标识符。 |
| virtual [LinkedResources](../../aspose.email/mailmessage/linkedresources/) { get; } | 获取嵌入在 HTML 正文中的资源，例如图像。 |
| virtual [MessageId](../../aspose.email/mailmessage/messageid/) { get; set; } | 获取或设置消息的唯一标识符（`Message-ID` 标头）。 |
| virtual [OriginalIsTnef](../../aspose.email/mailmessage/originalistnef/) { get; } | 获取指示消息是否从 TNEF 数据（winmail.dat）加载的值。 |
| [Preamble](../../aspose.email/mailmessage/preamble/) { get; set; } | 获取或设置第一个 MIME 边界之前的文本，通常是给不支持 MIME 的邮件客户端的备注。 |
| [PreferredTextEncoding](../../aspose.email/mailmessage/preferredtextencoding/) { get; set; } | 获取或设置在未指定其他编码时用于消息所有文本的编码。 |
| virtual [Priority](../../aspose.email/mailmessage/priority/) { get; set; } | 获取或设置消息的优先级：普通、低或高。 |
| [ReadReceiptTo](../../aspose.email/mailmessage/readreceiptto/) { get; set; } | 获取或设置请求回执的地址（`Disposition-Notification-To` 标头）。 |
| virtual [ReplyToList](../../aspose.email/mailmessage/replytolist/) { get; set; } | 获取或设置回复应发送到的地址（`Reply-To` 标头）。 |
| virtual [ReversePath](../../aspose.email/mailmessage/reversepath/) { get; set; } | 获取或设置退回地址（`Return-Path` 头）。发送消息时，它将作为信封发件人优先于[`Sender`](./sender/) 和 [`From`](./from/)。 |
| virtual [Sender](../../aspose.email/mailmessage/sender/) { get; set; } | 获取或设置代表作者发送邮件的代理（`Sender` 标头）。 |
| virtual [Sensitivity](../../aspose.email/mailmessage/sensitivity/) { get; set; } | 获取或设置邮件的敏感度：个人、私密或公司机密。 |
| virtual [Subject](../../aspose.email/mailmessage/subject/) { get; set; } | 获取或设置邮件的主题。 |
| virtual [SubjectEncoding](../../aspose.email/mailmessage/subjectencoding/) { get; set; } | 获取或设置主题的字符编码。 |
| [TimeZoneOffset](../../aspose.email/mailmessage/timezoneoffset/) { get; set; } | 获取或设置邮件日期所使用的 UTC 偏移量。 |
| virtual [To](../../aspose.email/mailmessage/to/) { get; set; } | 获取或设置收件人（To）。 |
| virtual [XMailer](../../aspose.email/mailmessage/xmailer/) { get; set; } | 获取或设置创建邮件的软件（`X-Mailer` 标头）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Load](../../aspose.email/mailmessage/load/#load)(Stream) | 从流加载消息。自动识别 MSG；其他数据将作为 EML 读取。 |
| static [Load](../../aspose.email/mailmessage/load/#load_2)(string) | 从文件加载消息。自动识别 MSG；其他文件将作为 EML 读取。 |
| static [Load](../../aspose.email/mailmessage/load/#load_1)(Stream, LoadOptions) | 按照选项选择的格式从流加载消息。 |
| static [Load](../../aspose.email/mailmessage/load/#load_3)(string, LoadOptions) | 按照选项选择的格式从文件加载消息。 |
| virtual [AddAlternateView](../../aspose.email/mailmessage/addalternateview/)(AlternateView) | 向邮件添加正文的备用视图。 |
| virtual [AddAttachment](../../aspose.email/mailmessage/addattachment/)(Attachment) | 向邮件添加附件。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature)(CmsSigner) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature_2)(X509Certificate2) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature_1)(CmsSigner, bool) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/#attachsignature_3)(X509Certificate2, bool) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [CheckBounced](../../aspose.email/mailmessage/checkbounced/)() | 检查邮件是否为退回（未投递报告），如果是，说明退回原因。 |
| virtual [CheckSignature](../../aspose.email/mailmessage/checksignature/)() | 验证邮件的签名。 |
| virtual [Clone](../../aspose.email/mailmessage/clone/)() | 创建邮件的副本。 |
| [CreateReadReceipt](../../aspose.email/mailmessage/createreadreceipt/)(string, string) | 为邮件创建已读回执。 |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/#decrypt)() | 使用证书存储中找到的证书解密邮件。 |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/#decrypt_1)(X509Certificate2) | 使用指定的证书解密邮件。 |
| [Dispose](../../aspose.email/mailmessage/dispose/)() | 释放邮件使用的资源，包括其附件。 |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/#encrypt)(X509Certificate2) | 创建针对单个收件人加密的邮件副本（S/MIME）。 |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/#encrypt_1)(X509Certificate2[]) | 创建针对多个收件人加密的邮件副本（S/MIME）。 |
| override [Equals](../../aspose.email/mailmessage/equals/)(object) | 确定指定的对象是否等于此邮件。 |
| [GetAlternateViewContent](../../aspose.email/mailmessage/getalternateviewcontent/)(string) | 获取指定媒体类型的备用视图内容。 |
| [GetEnumerator](../../aspose.email/mailmessage/getenumerator/)() | 返回遍历集合的枚举器。 |
| override [GetHashCode](../../aspose.email/mailmessage/gethashcode/)() | 返回邮件的哈希码。 |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/#gethtmlbodytext_1)(bool) | 获取 HTML 正文的文本，不包括标记。 |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/#gethtmlbodytext)(HyperlinkRenderingCallback) | 获取 HTML 正文的文本，不包括标记，并使用自定义方法呈现超链接。 |
| virtual [Import](../../aspose.email/mailmessage/import/)(Stream) | 用从流中读取的 EML 格式消息替换此消息的内容。 |
| [RecomposeTnefContent](../../aspose.email/mailmessage/recomposetnefcontent/)() | 重新构建从 TNEF 加载的消息的 TNEF 附件（winmail.dat），以便它反映对消息所做的更改。 |
| virtual [RemoveSignature](../../aspose.email/mailmessage/removesignature/)() | 返回一个不含签名的已签名消息的副本。 |
| virtual [Save](../../aspose.email/mailmessage/save/#save)(Stream) | 以 EML 格式将消息保存到流中。 |
| virtual [Save](../../aspose.email/mailmessage/save/#save_2)(string) | 以 EML 格式将消息保存到文件中，无论文件扩展名是什么。 |
| virtual [Save](../../aspose.email/mailmessage/save/#save_1)(Stream, SaveOptions) | 按照选项选择的格式将消息保存到流。 |
| virtual [Save](../../aspose.email/mailmessage/save/#save_3)(string, SaveOptions) | 按选项选择的格式将消息保存到文件中。 |
| virtual [SetHtmlBody](../../aspose.email/mailmessage/sethtmlbody/)(string, bool) | 设置 HTML 正文，可选地检测其编码。 |
| override [ToString](../../aspose.email/mailmessage/tostring/)() | 返回表示该消息的字符串。 |
| static [CheckSignature](../../aspose.email/mailmessage/checksignature/#checksignature)(Stream) | 验证从流中读取的 EML 格式消息的签名。 |
| static [CheckSignature](../../aspose.email/mailmessage/checksignature/#checksignature_1)(string) | 验证 EML 文件中消息的签名。 |

## 备注

使用[`Load`](./load/)加载消息，使用[`Save`](./save/)保存消息。若不提供选项，[`Load`](./load/) 会识别 MSG，否则读取 EML，[`Save`](./save/) 则写入 EML；如需其他格式，请传入 [`LoadOptions`](../loadoptions/) 或 [`SaveOptions`](../saveoptions/) 对象。要处理 Outlook 特定属性，请将消息转换为 [`MapiMessage`](../../aspose.email.mapi/mapimessage/)。

## 示例

以下示例展示了如何创建新的电子邮件消息并使用 SaveOptions 保存。

[C#]

```csharp
var message = new MailMessage
{
    // 设置消息的主题、Html 正文和发件人信息
    Subject = "New message created by Aspose.Email for .NET",
    HtmlBody = "<b>This line is in bold.</b> <br/> <br/>" +
               "<font color=blue>This line is in blue color</font>",
    From = new MailAddress("from@domain.com", "Sender Name", false)
};

// 添加 TO 收件人和添加 CC 收件人
message.To.Add(new MailAddress("to1@domain.com", "Recipient 1", false));
message.To.Add(new MailAddress("to2@domain.com", "Recipient 2", false));
message.CC.Add(new MailAddress("cc1@domain.com", "Recipient 3", false));
message.CC.Add(new MailAddress("cc2@domain.com", "Recipient 4", false));

// 将消息保存为 EML、EMLX、MSG 和 MHTML 格式
message.Save("CreateNewMailMessage_out.eml", SaveOptions.DefaultEml);
message.Save("CreateNewMailMessage_out.emlx", SaveOptions.CreateSaveOptions(MailMessageSaveType.EmlxFormat));
message.Save("CreateNewMailMessage_out.msg", SaveOptions.DefaultMsgUnicode);
message.Save("CreateNewMailMessage_out.mhtml", SaveOptions.DefaultMhtml);
```

[Visual Basic]

```csharp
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

### 另请参见

* interface [IMessage](../imessage/)
* interface [IPreferredTextEncodingProvider](../ipreferredtextencodingprovider/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


