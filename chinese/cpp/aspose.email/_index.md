---
title: "Aspose::Email 命名空间"
linktitle: "Aspose::Email"
articleTitle: "Aspose::Email"
second_title: "Aspose.Email for C++"
description: "Aspose::Email 命名空间提供用于创建、操作和保存电子邮件消息及其组件的类和枚举。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/
---

## Aspose::Email namespace

它包含用于处理附件、备用视图以及 EML 文件加载/保存选项的类型，使 C++ 应用程序能够进行全面的电子邮件处理。使用这些 API 可以以编程方式构建、修改和持久化电子邮件内容。


## 类

| 名称 | 描述 |
| --- | --- |
| [AlternateView](./alternateview/) | 表示查看消息的格式。 |
| [AlternateViewCollection](./alternateviewcollection/) | 表示 AlternateView 对象的集合。 |
| [AlternateViewRemovedEventArgs](./alternateviewremovedeventargs/) | 提供 AlternateViewCollection::AlternateViewRemoved 事件的数据。 |
| [Attachment](./attachment/) | 表示电子邮件附件。 |
| [AttachmentBase](./attachmentbase/) | 邮件附件的基类。 |
| [AttachmentCollection](./attachmentcollection/) | 表示电子邮件消息附件的集合。 |
| [EmlLoadOptions](./emlloadoptions/) | 允许在从 Eml 格式加载 MailMessage 时指定附加选项。 |
| [EmlSaveOptions](./emlsaveoptions/) | 允许在将 MailMessage 保存为 Eml 和 Emlx 时指定附加选项。 |
| [EmlValidationError](./emlvalidationerror/) | 表示 eml 验证错误信息。 |
| [EmlValidationErrorCollection](./emlvalidationerrorcollection/) | 表示 EmlValidationError 的集合 |
| [EmlxLoadOptions](./emlxloadoptions/) | 允许在从 Eml 格式加载 MailMessage 时指定附加选项。 |
| [FileFormatInfo](./fileformatinfo/) | 包含 FileFormatUtil 文件格式检测方法返回的数据。 |
| [GlobalFormattingOptions](./globalformattingoptions/) | 允许为所有新创建实例设置一些格式选项的类 |
| [HeaderType](./headertype/) | 表示互联网标准和 RFC 定义的可能出现的报头字段 |
| [HeadersFormattingOptions](./headersformattingoptions/) | 允许在将 MailMessage 保存为 Mhtml 或时指定报头格式选项。 |
| [HtmlLoadOptions](./htmlloadoptions/) | 允许在从 Html 格式加载 MailMessage 时指定附加选项。 |
| [HtmlSaveOptions](./htmlsaveoptions/) | 允许在将 MailMessage 保存为 Html 格式时指定附加选项。 |
| [IAttachment](./iattachment/) | 表示通用附件接口 |
| [IMailAddress](./imailaddress/) | 表示通用邮件地址接口 |
| [IMessage](./imessage/) | 表示通用消息接口 |
| [IMessageFormatter](./imessageformatter/) | 提供一种检索对象以进行消息格式化的机制。 |
| [IPreferredTextEncodingProvider](./ipreferredtextencodingprovider/) | 定义一个接口，用于能够定义 PreferredTextEncoding 的对象。 |
| [License](./license/) | 提供对组件授权的方法。 |
| [LinkedResource](./linkedresource/) | 表示消息中的嵌入资源。 |
| [LinkedResourceCollection](./linkedresourcecollection/) | 表示 LinkedResource 对象的集合 |
| [LinkedResourceRemovedEventArgs](./linkedresourceremovedeventargs/) | 继承自 EventArgs。 |
| [LoadOptions](./loadoptions/) | 这是一个抽象基类，供允许用户指定附加的类使用 |
| [MailAddress](./mailaddress/) | 表示消息的地址。 |
| [MailAddressCollection](./mailaddresscollection/) | 表示 MailAddress 对象的集合。 |
| [MailMessage](./mailmessage/) | 提供在自定义样式下处理超链接渲染的可能性。 |
| [MailMessageCollection](./mailmessagecollection/) | 表示 MailMessage 对象的集合。 |
| [MailMessageSaveType](./mailmessagesavetype/) | 表示邮件消息格式。它可以是 eml、msg 或 mhtml 格式。 |
| [MailboxInfo](./mailboxinfo/) | 表示邮箱中邮件的标识信息。 |
| [MessageFormat](./messageformat/) | 表示邮件消息格式。它可以是 eml、msg 或 mhtml 格式。 |
| [Metered](./metered/) | 提供设置计量密钥的方法。 |
| [MhtSaveOptions](./mhtsaveoptions/) | 允许在将 MailMessage 保存为 Mhtml 格式时指定额外选项。 |
| [MhtTemplateName](./mhttemplatename/) | 定义用于 Mhtml 格式化的已知报头名称。 |
| [MhtmlLoadOptions](./mhtmlloadoptions/) | 允许在从 Mhtml 格式加载 MailMessage 时指定额外选项。 |
| [MsgLoadOptions](./msgloadoptions/) | 允许在从 Msg 格式加载 MailMessage 时指定额外选项。 |
| [MsgSaveOptions](./msgsaveoptions/) | 此类允许用户在保存 MailMess 时指定额外设置。 |
| [ObjectIdentifier](./objectidentifier/) | 包含对象标识信息 |
| [ProgressEventHandlerInfo](./progresseventhandlerinfo/) | 此类表示可用于的转换进度信息。 |
| [ReferenceAttachment](./referenceattachment/) | 此类表示一个引用附件 |
| [ResourceHtmlRenderingEventArgs](./resourcehtmlrenderingeventargs/) | 表示 ResourceHtmlRendering 事件的附加参数。 |
| [SaveOptions](./saveoptions/) | 这是一个抽象基类，供允许用户指定附加的类使用 |
| [TnefLoadOptions](./tnefloadoptions/) | 允许在从 Tnef 格式加载 MailMessage 时指定额外选项。 |

## 枚举

| 名称 | 描述 |
| --- | --- |
| [AttachmentPermissionType](./attachmentpermissiontype/) | 与网页引用附件关联的权限类型数据。 |
| [AttachmentProviderType](./attachmentprovidertype/) | 操作该附件的 Web 服务类型。 |
| [ContactFieldsSet](./contactfieldsset/) | 枚举将在生成的 mhtml 中包含的联系人字段组。 |
| [DeliveryNotificationOptions](./deliverynotificationoptions/) | 指定投递通知。 |
| [EmlValidationErrorType](./emlvalidationerrortype/) | 枚举 eml 验证错误的类型。 |
| [FileCompatibilityMode](./filecompatibilitymode/) | 定义在加载或保存时必须进行的内部转换。 |
| [FileFormatType](./fileformattype/) | 枚举文件格式类型。 |
| [HtmlFormatOptions](./htmlformatoptions/) | 枚举 HTML 格式选项。 |
| [MailPriority](./mailpriority/) | 表示邮件优先级。 |
| [MailSensitivity](./mailsensitivity/) | 指定 MailMessage 的敏感度。 |
| [MhtFormatOptions](./mhtformatoptions/) | 枚举 Mht 格式选项 |
| [ParticipationStatus](./participationstatus/) | 识别日历用户的参与状态。 |
| [ProgressEventType](./progresseventtype/) | 发生的进度事件类型。 |
| [ResourceRenderingMode](./resourcerenderingmode/) | 提供设置在 HTML 中渲染资源的各种模式。 |

