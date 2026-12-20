---
title: "类 AmpMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Amp.AmpMessage 类。允许发送者在电子邮件中包含 AMP 组件的消息"
type: docs
weight: 120
url: /zh/net/aspose.email.amp/ampmessage/
---
## AmpMessage class

允许发送者在电子邮件中包含 AMP 组件的消息。

```csharp
public class AmpMessage : MailMessage
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AmpMessage](ampmessage/)() | 初始化 [`MailMessage`](../../aspose.email/mailmessage/) 类的新实例 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AlternateViews](../../aspose.email/mailmessage/alternateviews/) { get; } | 获取正文的备用视图：纯文本、HTML 和其他版本。 |
| virtual [AmpHtmlBody](../../aspose.email.amp/ampmessage/amphtmlbody/) { get; set; } | 获取消息正文的 AmpHtml 表示。 |
| virtual [Attachments](../../aspose.email/mailmessage/attachments/) { get; } | 获取消息的附件。 |
| virtual [Bcc](../../aspose.email/mailmessage/bcc/) { get; set; } | 获取或设置密送（BCC）收件人。 |
| virtual [Body](../../aspose.email/mailmessage/body/) { get; set; } | 获取或设置纯文本正文。当消息没有纯文本部分时，返回[`HtmlBody`](../../aspose.email/mailmessage/htmlbody/) 的文本（不含 HTML 标记）。 |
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
| virtual [ReversePath](../../aspose.email/mailmessage/reversepath/) { get; set; } | 获取或设置退回邮件的地址（`Return-Path` 标头）。当发送邮件时，它用作信封发件人，优先于 [`Sender`](../../aspose.email/mailmessage/sender/) 和 [`From`](../../aspose.email/mailmessage/from/)。 |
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
| virtual [AddAlternateView](../../aspose.email/mailmessage/addalternateview/)(AlternateView) | 向邮件添加正文的备用视图。 |
| [AddAmpComponent](../../aspose.email.amp/ampmessage/addampcomponent/)(AmpComponent) | 向此邮件添加 Amp 组件。 |
| virtual [AddAttachment](../../aspose.email/mailmessage/addattachment/)(Attachment) | 向邮件添加附件。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(CmsSigner) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(X509Certificate2) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(CmsSigner, bool) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [AttachSignature](../../aspose.email/mailmessage/attachsignature/)(X509Certificate2, bool) | 创建邮件的签名副本（S/MIME）。该副本为只读。 |
| virtual [CheckBounced](../../aspose.email/mailmessage/checkbounced/)() | 检查邮件是否为退回（未投递报告），如果是，说明退回原因。 |
| virtual [CheckSignature](../../aspose.email/mailmessage/checksignature/)() | 验证邮件的签名。 |
| virtual [Clone](../../aspose.email/mailmessage/clone/)() | 创建邮件的副本。 |
| [CreateReadReceipt](../../aspose.email/mailmessage/createreadreceipt/)(string, string) | 为邮件创建已读回执。 |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/)() | 使用证书存储中找到的证书解密邮件。 |
| virtual [Decrypt](../../aspose.email/mailmessage/decrypt/)(X509Certificate2) | 使用指定的证书解密邮件。 |
| [Dispose](../../aspose.email/mailmessage/dispose/)() | 释放邮件使用的资源，包括其附件。 |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/)(X509Certificate2) | 创建针对单个收件人加密的邮件副本（S/MIME）。 |
| virtual [Encrypt](../../aspose.email/mailmessage/encrypt/)(X509Certificate2[]) | 创建针对多个收件人加密的邮件副本（S/MIME）。 |
| override [Equals](../../aspose.email/mailmessage/equals/)(object) | 确定指定的对象是否等于此邮件。 |
| [GetAlternateViewContent](../../aspose.email/mailmessage/getalternateviewcontent/)(string) | 获取指定媒体类型的备用视图内容。 |
| [GetEnumerator](../../aspose.email/mailmessage/getenumerator/)() | 返回遍历集合的枚举器。 |
| override [GetHashCode](../../aspose.email/mailmessage/gethashcode/)() | 返回邮件的哈希码。 |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/)(bool) | 获取 HTML 正文的文本，不包括标记。 |
| virtual [GetHtmlBodyText](../../aspose.email/mailmessage/gethtmlbodytext/)(HyperlinkRenderingCallback) | 获取 HTML 正文的文本，不包括标记，并使用自定义方法呈现超链接。 |
| virtual [Import](../../aspose.email/mailmessage/import/)(Stream) | 用从流中读取的 EML 格式消息替换此消息的内容。 |
| [RecomposeTnefContent](../../aspose.email/mailmessage/recomposetnefcontent/)() | 重新构建从 TNEF 加载的消息的 TNEF 附件（winmail.dat），以便它反映对消息所做的更改。 |
| virtual [RemoveSignature](../../aspose.email/mailmessage/removesignature/)() | 返回一个不含签名的已签名消息的副本。 |
| virtual [Save](../../aspose.email/mailmessage/save/)(Stream) | 以 EML 格式将消息保存到流中。 |
| virtual [Save](../../aspose.email/mailmessage/save/)(string) | 以 EML 格式将消息保存到文件中，无论文件扩展名是什么。 |
| override [Save](../../aspose.email.amp/ampmessage/save/#save_1)(Stream, SaveOptions) | 将消息保存为流 |
| virtual [Save](../../aspose.email/mailmessage/save/)(string, SaveOptions) | 按选项选择的格式将消息保存到文件中。 |
| virtual [SetHtmlBody](../../aspose.email/mailmessage/sethtmlbody/)(string, bool) | 设置 HTML 正文，可选地检测其编码。 |
| override [ToString](../../aspose.email/mailmessage/tostring/)() | 返回表示该消息的字符串。 |

### 另请参见

* class [MailMessage](../../aspose.email/mailmessage/)
* namespace [Aspose.Email.Amp](../../aspose.email.amp/)
* assembly [Aspose.Email](../../)


