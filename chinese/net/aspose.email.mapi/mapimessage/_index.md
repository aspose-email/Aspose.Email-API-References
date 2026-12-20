---
title: "类 MapiMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiMessage 类。表示 Outlook 消息，即 MSG 文件的内容。"
type: docs
weight: 17410
url: /zh/net/aspose.email.mapi/mapimessage/
---
## MapiMessage class

表示一个 Outlook 消息：MSG 文件的内容。

```csharp
public sealed class MapiMessage : MapiMessageItemBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiMessage](mapimessage/#constructor)() | 初始化 `MapiMessage` 类的新实例：一个空消息。 |
| [MapiMessage](mapimessage/#constructor_1)(OutlookMessageFormat) | 初始化 `MapiMessage` 类的新实例：指定格式的空消息。 |
| [MapiMessage](mapimessage/#constructor_2)(string, string, string, string) | 初始化 `MapiMessage` 类的新实例，包含发件人、收件人、主题和正文，使用 Unicode 格式。 |
| [MapiMessage](mapimessage/#constructor_3)(string, string, string, string, OutlookMessageFormat) | 初始化 `MapiMessage` 类的新实例，包含发件人、收件人、主题和正文，使用指定的格式。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Attachments](../../aspose.email.mapi/mapimessageitembase/attachments/) { get; } | 获取该项目的附件。 |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | 获取或设置项目的计费信息。 |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | 获取或设置项目的纯文本正文。 |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | 获取项目的正文，以 HTML 形式，从 [`BodyRtf`](../mapimessageitembase/bodyrtf/) 转换而来；如果没有 RTF 正文，则为空字符串。 |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | 获取或设置项目的正文（RTF 格式）。 |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | 获取正文的格式：纯文本、HTML 或 RTF。 |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | 获取或设置项目的类别。 |
| [ClientSubmitTime](../../aspose.email.mapi/mapimessage/clientsubmittime/) { get; set; } | 获取或设置发件人发送消息的日期和时间。 |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | 获取或设置与项目关联的公司名称。 |
| [ConversationTopic](../../aspose.email.mapi/mapimessage/conversationtopic/) { get; } | 获取消息所属对话的主题：其第一条消息的主题，不含前缀。 |
| [DeliveryTime](../../aspose.email.mapi/mapimessage/deliverytime/) { get; set; } | 获取或设置消息的投递日期和时间。 |
| [DisplayBcc](../../aspose.email.mapi/mapimessage/displaybcc/) { get; } | 获取密送收件人的显示名称，使用分号 (`;`) 分隔。 |
| [DisplayCc](../../aspose.email.mapi/mapimessage/displaycc/) { get; } | 获取抄送收件人的显示名称，使用分号 (`;`) 分隔。 |
| [DisplayName](../../aspose.email.mapi/mapimessage/displayname/) { get; } | 获取消息的显示名称。 |
| [DisplayNamePrefix](../../aspose.email.mapi/mapimessage/displaynameprefix/) { get; } | 获取显示名称的前缀，例如称谓。 |
| [DisplayTo](../../aspose.email.mapi/mapimessage/displayto/) { get; } | 获取收件人的显示名称，使用分号 (`;`) 分隔。 |
| [Flags](../../aspose.email.mapi/mapimessage/flags/) { get; } | 获取消息的标志，例如已读、未发送或有附件。 |
| [Headers](../../aspose.email.mapi/mapimessage/headers/) { get; set; } | 获取或设置消息的 Internet 头部信息。 |
| [InternetMessageId](../../aspose.email.mapi/mapimessage/internetmessageid/) { get; } | 获取消息的 `Message-ID`。 |
| [IsEncrypted](../../aspose.email.mapi/mapimessage/isencrypted/) { get; } | 获取指示消息是否已加密（S/MIME）的值。 |
| [IsSigned](../../aspose.email.mapi/mapimessage/issigned/) { get; } | 获取指示消息是否已数字签名的值。 |
| [IsTemplate](../../aspose.email.mapi/mapimessage/istemplate/) { get; } | 获取一个值，指示该消息是否为 Outlook 模板 (.oft)。 |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | 获取邮件服务器上项目的标识符，适用于从服务器获取的项目；否则为 `null`。 |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | 获取或设置项目的消息类，例如电子邮件的 `IPM.Note`。该类决定项目的类型。 |
| [MessageFormat](../../aspose.email.mapi/mapimessage/messageformat/) { get; } | 获取消息的格式：Unicode 或 ANSI。 |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | 获取或设置项目的里程信息。 |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | 获取项目的命名属性。 |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | 获取命名属性与其存储标签之间的映射关系。 |
| [NormalizedSubject](../../aspose.email.mapi/mapimessage/normalizedsubject/) { get; } | 获取不含前缀的主题，例如 `RE:`。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | 获取项目的属性流。 |
| [ReadReceiptRequested](../../aspose.email.mapi/mapimessage/readreceiptrequested/) { get; set; } | 获取或设置一个值，指示是否请求已读回执。 |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | 获取或设置项目的收件人。 |
| [ReplyTo](../../aspose.email.mapi/mapimessage/replyto/) { get; set; } | 获取或设置回复发送到的地址，使用分号 (`;`) 分隔。 |
| [SenderAddressType](../../aspose.email.mapi/mapimessage/senderaddresstype/) { get; } | 获取发件人地址的类型，例如 `SMTP` 或 `EX`。 |
| [SenderEmailAddress](../../aspose.email.mapi/mapimessage/senderemailaddress/) { get; set; } | 获取或设置消息发件人的电子邮件地址。 |
| [SenderName](../../aspose.email.mapi/mapimessage/sendername/) { get; set; } | 获取或设置消息发件人的显示名称。 |
| [SenderSmtpAddress](../../aspose.email.mapi/mapimessage/sendersmtpaddress/) { get; set; } | 获取或设置发件人的 SMTP 地址。 |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | 获取或设置项目的敏感度：普通、个人、私密或机密。 |
| [SentRepresentingAddressType](../../aspose.email.mapi/mapimessage/sentrepresentingaddresstype/) { get; } | 获取代表其发送消息的用户的地址类型。 |
| [SentRepresentingEmailAddress](../../aspose.email.mapi/mapimessage/sentrepresentingemailaddress/) { get; set; } | 获取或设置代表其发送消息的用户的电子邮件地址。 |
| [SentRepresentingName](../../aspose.email.mapi/mapimessage/sentrepresentingname/) { get; set; } | 获取或设置代表其发送消息的用户的显示名称。 |
| [SentRepresentingSmtpAddress](../../aspose.email.mapi/mapimessage/sentrepresentingsmtpaddress/) { get; } | 获取代表其发送消息的用户的 SMTP 地址。 |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | 获取或设置邮件的主题。 |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | 获取主题的前缀，例如 `RE: ` 或 `FW: `。 |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | 获取项目的子存储。 |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | 获取项目的类型，由其消息类决定。 |
| [TransportMessageHeaders](../../aspose.email.mapi/mapimessage/transportmessageheaders/) { get; } | 获取消息的 Internet 头部信息，作为单个字符串。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage)(MailMessage) | 从 [`MailMessage`](../../aspose.email/mailmessage/) 创建消息。 |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage_2)(Stream) | 从流中创建 EML 格式的消息。 |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage_3)(string) | 从 EML 文件创建消息。 |
| static [FromMailMessage](../../aspose.email.mapi/mapimessage/frommailmessage/#frommailmessage_1)(MailMessage, MapiConversionOptions) | 使用指定的选项从 [`MailMessage`](../../aspose.email/mailmessage/) 创建消息。 |
| static [FromProperties](../../aspose.email.mapi/mapimessage/fromproperties/)(MapiPropertyCollection) | 从 MAPI 属性集合创建消息。 |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load)(Stream) | 从流加载消息。 |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load_2)(string) | 从文件加载消息。 |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load_1)(Stream, LoadOptions) | 使用指定的选项从流加载消息。 |
| static [Load](../../aspose.email.mapi/mapimessage/load/#load_3)(string, LoadOptions) | 使用指定的选项从文件加载消息。 |
| static [LoadFromTnef](../../aspose.email.mapi/mapimessage/loadfromtnef/#loadfromtnef)(Stream) | 从流中以 TNEF 格式加载消息（winmail.dat 附件的内容）。 |
| static [LoadFromTnef](../../aspose.email.mapi/mapimessage/loadfromtnef/#loadfromtnef_1)(string) | 从文件中以 TNEF 格式加载消息，例如 winmail.dat。 |
| [AddCustomProperty](../../aspose.email.mapi/mapimessage/addcustomproperty/#addcustomproperty)(MapiProperty, string) | 添加具有字符串名称的自定义命名属性。 |
| [AddCustomProperty](../../aspose.email.mapi/mapimessage/addcustomproperty/#addcustomproperty_1)(MapiPropertyType, byte[], string) | 添加具有字符串名称的自定义命名属性。 |
| [CheckBounced](../../aspose.email.mapi/mapimessage/checkbounced/)() | 检查邮件是否为退回（未投递报告），如果是，说明退回原因。 |
| [CheckSignature](../../aspose.email.mapi/mapimessage/checksignature/)() | 验证消息的数字签名。 |
| [Clone](../../aspose.email.mapi/mapimessage/clone/)() | 创建邮件的副本。 |
| [Decrypt](../../aspose.email.mapi/mapimessage/decrypt/#decrypt)() | 使用证书存储中找到的证书解密邮件。 |
| [Decrypt](../../aspose.email.mapi/mapimessage/decrypt/#decrypt_1)(X509Certificate2) | 使用指定的证书解密邮件。 |
| virtual [Dispose](../../aspose.email.mapi/mapimessageitembase/dispose/)() | 释放项目使用的资源。 |
| [GetCustomProperties](../../aspose.email.mapi/mapimessage/getcustomproperties/)() | 获取消息的自定义命名属性。 |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | 通过描述符获取项目的 MAPI 属性。 |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | 获取属性的布尔值。 |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | 获取属性的字节值。 |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | 获取属性的值，作为日期和时间。 |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | 获取属性的值，作为 32 位整数。 |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | 获取属性的值，作为 64 位整数。 |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | 获取属性的值，作为 16 位整数。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | 从项目中移除属性，包括其命名属性映射。 |
| [RemoveSignature](../../aspose.email.mapi/mapimessage/removesignature/)() | 返回一个不含签名的已签名消息的副本。 |
| [Save](../../aspose.email.mapi/mapimessage/save/#save)(Stream) | 以 MSG 格式将消息保存到流中。 |
| [Save](../../aspose.email.mapi/mapimessage/save/#save_2)(string) | 以 MSG 格式将消息保存到文件中。 |
| [Save](../../aspose.email.mapi/mapimessage/save/#save_1)(Stream, SaveOptions) | 按照选项选择的格式（如 MSG、OFT、EML、EMLX、HTML 或 MHTML）将消息保存到流中。 |
| [Save](../../aspose.email.mapi/mapimessage/save/#save_3)(string, SaveOptions) | 按照选项选择的格式（如 MSG、OFT、EML、EMLX、HTML 或 MHTML）将消息保存到文件中。 |
| [SaveAsTnef](../../aspose.email.mapi/mapimessage/saveastnef/#saveastnef)(Stream) | 以 TNEF 格式（winmail.dat 的格式）将消息保存到流中。 |
| [SaveAsTnef](../../aspose.email.mapi/mapimessage/saveastnef/#saveastnef_1)(string) | 以 TNEF 格式（winmail.dat 的格式）将消息保存到文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync_1)(Stream, CancellationToken) | 异步将此 `MapiMessage` 保存到指定的流中。 |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync_3)(string, CancellationToken) | 异步将此 `MapiMessage` 保存到指定的文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync)(Stream, SaveOptions, CancellationToken) | 异步将此 `MapiMessage` 按指定选项保存到指定的流中。 |
| [SaveAsync](../../aspose.email.mapi/mapimessage/saveasync/#saveasync_2)(string, SaveOptions, CancellationToken) | 异步将此 `MapiMessage` 按指定选项保存到指定的文件中。 |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | 以指定格式设置项目的正文。 |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | 以指定格式设置项目的正文，可选压缩。 |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | 以 RTF 格式设置项目的正文，可选压缩。 |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | 设置消息的标志，例如已读或未发送。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | 添加属性，或替换具有相同标签的属性。 |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | 设置项目的 MAPI 属性的值。 |
| [SetStringPropertyValue](../../aspose.email.mapi/mapimessage/setstringpropertyvalue/)(long, string) | 设置字符串属性的值，使用消息的字符串格式（Unicode 或 ANSI）。 |
| [ToMailMessage](../../aspose.email.mapi/mapimessage/tomailmessage/)(MailConversionOptions) | 使用指定的选项将消息转换为 [`MailMessage`](../../aspose.email/mailmessage/)。 |
| [ToMapiMessageItem](../../aspose.email.mapi/mapimessage/tomapimessageitem/)() | 将消息转换为与其消息类匹配的项类，例如针对 `IPM.Contact` 的 [`MapiContact`](../mapicontact/)。 |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | 获取属性的字节值。 |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | 如果属性存在，获取属性的值，作为日期和时间。 |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | 如果属性存在，获取属性的值，作为 32 位整数。 |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | 如果属性存在，获取属性的值，作为 64 位整数。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | 如果属性存在，获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | 如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。 |
| static [DestroyAttachments](../../aspose.email.mapi/mapimessage/destroyattachments/)(string) | 从 MSG 文件中删除所有附件并覆盖该文件。附件未被读取，这比 [`RemoveAttachments`](./removeattachments/) 更快。 |
| static [IsMsgFormat](../../aspose.email.mapi/mapimessage/ismsgformat/#ismsgformat)(Stream) | 确定流是否包含 MSG 格式的消息。 |
| static [IsMsgFormat](../../aspose.email.mapi/mapimessage/ismsgformat/#ismsgformat_1)(string) | 确定文件是否为 MSG 格式。 |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync_1)(Stream, CancellationToken) | 异步从指定的流加载 `MapiMessage`。 |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync_3)(string, CancellationToken) | 异步从指定的文件加载 `MapiMessage`。 |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync)(Stream, LoadOptions, CancellationToken) | 异步从指定的流使用指定选项加载 `MapiMessage`。 |
| static [LoadAsync](../../aspose.email.mapi/mapimessage/loadasync/#loadasync_2)(string, LoadOptions, CancellationToken) | 异步从指定的文件使用指定选项加载 `MapiMessage`。 |
| static [RemoveAttachments](../../aspose.email.mapi/mapimessage/removeattachments/)(string) | 从 MSG 文件中删除所有附件，覆盖该文件，并返回已删除的附件。 |

## 备注

使用 [`Load`](./load/) 加载消息，使用构造函数或通过 [`MailMessage`](../../aspose.email/mailmessage/) 的 [`FromMailMessage`](./frommailmessage/) 创建消息，并使用 [`Save`](./save/) 保存。存储在 MSG 文件中的其他 Outlook 项——联系人、约会、任务等——也会加载为 `MapiMessage`；[`ToMapiMessageItem`](./tomapimessageitem/) 将它们转换为相应的类。

## 示例

以下示例演示如何读取 Outlook 消息文件。

[C#]

```csharp
//打开 Outlook 消息文件
MapiMessage msg = MapiMessage.Load(@"c:\outlookmessage.msg");

/read subject
onsole.WriteLine("Subject:" + msg.Subject);

/sender name
onsole.WriteLine("From:" + msg.SenderName);

/message body
onsole.WriteLine("Body:" + msg.Body);

/Attachments
oreach(MapiAttachment att in msg.Attachments)

   Console.WriteLine("Attachment Name:"+att.FileName);
   att.Save(att.FileName);
    
```

[Visual Basic]

```csharp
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

### 另请参见

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


