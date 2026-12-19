---
title: "Aspose.Email"
second_title: "Aspose.Email 的 .NET API 参考"
description: "用于在 EML、MSG、MHTML 和 HTML 格式中创建、加载、转换和保存电子邮件消息的核心 API。请从此处开始"
type: docs
weight: 10
url: /zh/net/aspose.email/
---
核心 API 用于创建、加载、转换和保存 EML、MSG、MHTML 和 HTML 格式的电子邮件。从这里开始。

## 类

| 类 | 描述 |
| --- | --- |
| [AlternateView](./alternateview/) | 消息正文的一种表示形式，例如纯文本或 HTML。消息可以携带多个表示，邮件客户端会显示其支持的最佳版本。 |
| [AlternateViewCollection](./alternateviewcollection/) | 消息的备用视图。 |
| [AlternateViewRemovedEventArgs](./alternateviewremovedeventargs/) | 提供在从消息中移除备用视图时触发的事件数据。 |
| [AsposeArgumentException](./asposeargumentexception/) | 当传递给方法的参数无效时抛出的异常。 |
| [AsposeArgumentNullException](./asposeargumentnullexception/) | 当向不接受 `null` 的方法传递 `null` 时抛出的异常。 |
| [AsposeArgumentOutOfRangeException](./asposeargumentoutofrangeexception/) | 当参数超出允许值范围时抛出的异常。 |
| [AsposeBadServerResponceException](./asposebadserverresponceexception/) | 当服务器返回客户端无法处理的响应时抛出的异常。 |
| [AsposeException](./asposeexception/) | Aspose.Email 抛出的异常的基类。 |
| [AsposeInvalidDataException](./asposeinvaliddataexception/) | 当数据格式无效时抛出的异常。 |
| [AsposeInvalidEnumArgumentException](./asposeinvalidenumargumentexception/) | 当参数不是其枚举的有效值时抛出的异常。 |
| [AsposeInvalidOperationException](./asposeinvalidoperationexception/) | 当方法调用对对象的当前状态无效时抛出的异常。 |
| [AsposeNotSupportedException](./asposenotsupportedexception/) | 当方法或参数值不受支持，或流不支持请求的读取、定位或写入时抛出的异常。 |
| [Attachment](./attachment/) | 表示可以添加到 [`MailMessage`](../aspose.email/mailmessage/) 的电子邮件附件。此类提供管理附件内容、名称、内容类型、编码和内容处置的功能。它支持包括普通文件、嵌入消息（message/rfc822）和 TNEF 格式消息在内的多种附件类型。 |
| [AttachmentBase](./attachmentbase/) | 附件、备用视图和链接资源的基类：具有其内容和标头的 MIME 部分。 |
| [AttachmentCollection](./attachmentcollection/) | 消息的附件。 |
| [BuildVersionInfo](./buildversioninfo/) | 提供产品的名称和版本。 |
| [ConversionProgressEventHandler](./conversionprogresseventhandler/) | 表示处理转换进度事件的方法。 |
| [ElementProcessingException](./elementprocessingexception/) | 当批处理操作的某个元素失败时记录的异常，例如获取一组中的一条消息；其余元素仍会继续处理。 |
| [EmlLoadOptions](./emlloadoptions/) | 提供控制如何从 EML 格式加载 [`MailMessage`](../aspose.email/mailmessage/) 实例的选项。此类允许您自定义特定 EML 功能的加载行为，例如 TNEF 附件处理和嵌入消息的保留。 |
| [EmlSaveOptions](./emlsaveoptions/) | 提供控制如何将 [`MailMessage`](../aspose.email/mailmessage/) 实例保存为 EML 和 EMLX 格式的选项。此类允许您自定义保存行为，以实现嵌入消息格式保留、TNEF 处理、已签名消息完整性以及边界模板配置等功能。 |
| [EmlValidationError](./emlvalidationerror/) | 在消息的 MIME 结构中发现的错误。 |
| [EmlValidationErrorCollection](./emlvalidationerrorcollection/) | 一组 [`EmlValidationError`](../aspose.email/emlvalidationerror/) 对象。 |
| [EmlxLoadOptions](./emlxloadoptions/) | 提供控制如何从 EMLX 格式加载 [`MailMessage`](../aspose.email/mailmessage/) 实例的选项。此类继承自 [`LoadOptions`](../aspose.email/loadoptions/)，专为 Apple Mail EMLX 文件格式设计。 |
| [ExchangeException](./exchangeexception/) | 当与 Microsoft Exchange Server 的通信失败时抛出的异常。 |
| [FileCorruptedException](./filecorruptedexception/) | 当文件损坏且无法读取时抛出的异常。 |
| [FileFormatInfo](./fileformatinfo/) | 由 `FileFormatUtil.DetectFileFormat` 检测到的文件格式信息。 |
| [FormatNotSupportedException](./formatnotsupportedexception/) | 当文档的格式未被识别或不受支持时抛出的异常。 |
| [GlobalFormattingOptions](./globalformattingoptions/) | 每个新建的 [`HtmlSaveOptions`](../aspose.email/htmlsaveoptions/) 和 [`MhtSaveOptions`](../aspose.email/mhtsaveoptions/) 对象的默认标题格式。 |
| [GoogleClientException](./googleclientexception/) | 当对 Google 服务的请求失败时抛出的异常。 |
| [HeadersFormattingOptions](./headersformattingoptions/) | 用于将消息保存为 HTML 或 MHTML 的选项的基类：标题的格式、显示方式以及嵌入资源的渲染方式。 |
| [HeaderType](./headertype/) | 标识互联网消息的标准标题，例如 `From`、`Subject` 或 `Content-Type`。 |
| [HtmlLoadOptions](./htmlloadoptions/) | 提供控制如何从 HTML 格式加载 [`MailMessage`](../aspose.email/mailmessage/) 实例的选项。此类允许您指定资源路径并在将 HTML 消息转换为 MailMessage 对象时控制纯文本视图的生成。 |
| [HtmlSaveOptions](./htmlsaveoptions/) | 提供控制如何将 [`MailMessage`](../aspose.email/mailmessage/) 实例保存为 HTML 格式的选项。此类允许您在将电子邮件消息转换为 HTML 文件时自定义 HTML 输出格式、资源渲染模式和编码行为。 |
| [HyperlinkRenderingCallback](./hyperlinkrenderingcallback/) | 表示将 HTML 正文中的超链接渲染为文本的方法，供 [`GetHtmlBodyText`](../aspose.email/mailmessage/gethtmlbodytext/) 使用。 |
| [ImapException](./imapexception/) | 当 IMAP 客户端无法完成操作时抛出的异常。 |
| [License](./license/) | 提供对组件进行授权的方法。 |
| [LinkedResource](./linkedresource/) | 表示可以在电子邮件中通过 [`AlternateView`](../aspose.email/alternateview/) 引用的嵌入资源（如图像或文件）。链接资源通常用于使用 Content-ID 引用将图像、字体或其他资产直接嵌入 HTML 邮件内容中。 |
| [LinkedResourceCollection](./linkedresourcecollection/) | 嵌入在备用视图或消息中的资源。 |
| [LinkedResourceRemovedEventArgs](./linkedresourceremovedeventargs/) | 提供在从消息中移除链接资源时触发的事件的数据。 |
| [LoadOptions](./loadoptions/) | 作为从各种电子邮件格式（EML、EMLX、HTML、MHTML 等）加载 [`MailMessage`](../aspose.email/mailmessage/) 时特定格式选项的抽象基类。此类提供文本编码、嵌入消息格式保留和签名处理等通用配置属性。 |
| [MailAddress](./mailaddress/) | 表示一个电子邮件地址，支持显示名称、编码和地址解析。此类提供在电子邮件消息中处理电子邮件地址的功能，包括显示名称、用户名、主机和原始地址等属性。它支持对显示名称中的国际字符进行正确编码，并根据 SMTP 标准验证电子邮件地址。 |
| [MailAddressCollection](./mailaddresscollection/) | 电子邮件地址列表，例如消息的收件人。 |
| [MailboxInfo](./mailboxinfo/) | 标识服务器上邮箱中的一条消息。 |
| [MailException](./mailexception/) | 当邮件消息无法处理时抛出的异常。 |
| [MailMessage](./mailmessage/) | 表示一封电子邮件：其标题、正文、附件和收件人。可以从 EML、MSG、MHTML、HTML 等格式加载或保存，并通过邮件客户端发送。 |
| [MailMessageCollection](./mailmessagecollection/) | [`MailMessage`](../aspose.email/mailmessage/) 对象的集合。 |
| [MailMessageSaveType](./mailmessagesavetype/) | 定义消息可以保存的格式。将其中一种格式传递给 [`CreateSaveOptions`](../aspose.email/saveoptions/createsaveoptions/) 以获取该格式的选项。 |
| [MessageAcceptanceCallback](./messageacceptancecallback/) | 表示决定消息是否包含在转换中的方法。 |
| [MessageFormat](./messageformat/) | 定义消息可以加载的格式。 |
| [Metered](./metered/) | 使用计量（按使用付费）密钥对产品进行授权并报告使用情况。 |
| [MhtmlLoadOptions](./mhtmlloadoptions/) | 提供控制 [`MailMessage`](../aspose.email/mailmessage/) 实例从 MHTML 格式加载方式的选项。此类允许自定义 MHTML（MIME HTML）文件的加载行为，特别是处理可能嵌入消息中的 TNEF 附件。 |
| [MhtSaveOptions](./mhtsaveoptions/) | 提供控制 [`MailMessage`](../aspose.email/mailmessage/) 实例保存为 MHTML 格式方式的选项。此类允许在将电子邮件转换为 MHTML（MIME HTML）文件时自定义 MHTML 输出格式、附件处理、标题保留以及资源渲染行为。 |
| [MhtTemplateName](./mhttemplatename/) | 当消息保存为 HTML 或 MHTML 时可呈现的标题名称。 |
| [MsgLoadOptions](./msgloadoptions/) | 提供控制 [`MailMessage`](../aspose.email/mailmessage/) 实例从 MSG 格式加载方式的选项。此类允许自定义 Outlook MSG 文件的加载行为，包括 TNEF 附件处理、RTF 正文保留、电子邮件地址保留以及超时配置。 |
| [MsgSaveOptions](./msgsaveoptions/) | 将 [`MailMessage`](../aspose.email/mailmessage/) 保存为 Outlook MSG 格式的选项，可使用 ANSI 或 Unicode 字符串，或保存为 Outlook 模板（OFT）。 |
| [ObjectIdentifier](./objectidentifier/) | 对象在其来源服务器上的标识符。 |
| [Pop3Exception](./pop3exception/) | 当 POP3 客户端无法完成操作时抛出的异常。 |
| [ProgressEventHandlerInfo](./progresseventhandlerinfo/) | 关于转换进度的信息，传递给 [`ConversionProgressEventHandler`](../aspose.email/conversionprogresseventhandler/)。 |
| [ReferenceAttachment](./referenceattachment/) | 附件是指向云存储（如 OneDrive）中文件的链接，而不是文件本身。 |
| [ResourceHtmlRenderingEventArgs](./resourcehtmlrenderingeventargs/) | 为 [`ResourceHtmlRendering`](../aspose.email/headersformattingoptions/resourcehtmlrendering/) 事件提供数据：在 HTML 中为附件呈现的内容。 |
| [SaveOptions](./saveoptions/) | 作为将 [`MailMessage`](../aspose.email/mailmessage/) 保存为各种电子邮件格式（EML、EMLX、MSG、MHTML、HTML 等）时的格式特定选项的抽象基类。此类提供通用配置属性，如自定义进度处理程序和保存类型配置。 |
| [SecureEmailManager](./secureemailmanager/) | 提供处理安全电子邮件的方法，包括 S/MIME 签名和加密操作。此类支持使用 X.509 证书和 PKCS#7/CMS 标准进行数字签名验证、消息解密以及对电子邮件进行签名。 |
| [SignatureOptions](./signatureoptions/) | 对消息进行签名的选项。 |
| [SmimeResult](./smimeresult/) | 验证消息签名的结果。 |
| [SmtpException](./smtpexception/) | 当 SMTP 客户端无法完成操作时抛出的异常。 |
| [SSPIException](./sspiexception/) | 当 Windows 集成身份验证 (SSPI) 失败时抛出的异常。 |
| [TimeoutException](./timeoutexception/) | 当操作未在分配的时间内完成时抛出的异常。 |
| [TnefLoadOptions](./tnefloadoptions/) | 提供控制如何从 TNEF（传输中立封装格式）加载 [`MailMessage`](../aspose.email/mailmessage/) 实例的选项。此类主要用于处理可能包含富文本格式和嵌入对象的 Microsoft Outlook TNEF 附件（winmail.dat）。 |
## 接口

| 接口 | 描述 |
| --- | --- |
| [IAttachment](./iattachment/) | 附件的通用接口。 |
| [IMailAddress](./imailaddress/) | 电子邮件地址的通用接口。 |
| [IMessage](./imessage/) | 消息的通用接口。 |
| [IMessageFormatter](./imessageformatter/) | 格式化消息，例如在保存之前将其标头写入正文。 |
| [IPreferredTextEncodingProvider](./ipreferredtextencodingprovider/) | 具有首选文本编码的对象，在未指定其他编码时用于其文本。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [AttachmentPermissionType](./attachmentpermissiontype/) | 定义谁可以查看或编辑云（引用）附件的文件。 |
| [AttachmentProviderType](./attachmentprovidertype/) | 定义保存引用附件文件的云存储服务。 |
| [ContactFieldsSet](./contactfieldsset/) | 定义将联系人保存为 MHTML 时写入的联系字段组。可以组合这些值。 |
| [DeliveryNotificationOptions](./deliverynotificationoptions/) | 定义 SMTP 服务器何时向发件人发送投递状态通知。可以组合这些值。 |
| [EmlValidationErrorType](./emlvalidationerrortype/) | 定义消息 MIME 结构中的错误类型。 |
| [FileCompatibilityMode](./filecompatibilitymode/) | 定义在加载或保存消息时应用的转换。可以组合这些值。 |
| [FileFormatType](./fileformattype/) | 定义可以检测的文件格式。 |
| [HtmlFormatOptions](./htmlformatoptions/) | 定义将消息保存为 HTML 的选项。可以组合这些值。 |
| [MailPriority](./mailpriority/) | 定义消息的优先级。 |
| [MailSensitivity](./mailsensitivity/) | 定义消息的敏感性。 |
| [MhtFormatOptions](./mhtformatoptions/) | 定义将消息保存为 MHTML 的选项。可以组合这些值。 |
| [ParticipationStatus](./participationstatus/) | 定义与会者对会议请求的响应。 |
| [ProgressEventType](./progresseventtype/) | 定义报告给进度处理程序的转换阶段。 |
| [ResourceRenderingMode](./resourcerenderingmode/) | 定义附件和其他资源如何呈现为 HTML。 |


