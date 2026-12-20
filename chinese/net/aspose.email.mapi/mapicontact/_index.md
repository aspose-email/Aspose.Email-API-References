---
title: "类 MapiContact"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiContact 类。表示一个 MAPI 联系人项。"
type: docs
weight: 17110
url: /zh/net/aspose.email.mapi/mapicontact/
---
## MapiContact class

表示一个 MAPI 联系人项。

```csharp
public sealed class MapiContact : MapiMessageItemBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiContact](mapicontact/#constructor)() | 初始化 `MapiContact` 类的新实例。 |
| [MapiContact](mapicontact/#constructor_1)(string, string) | 使用指定的详细信息初始化 `MapiContact` 类的新实例。 |
| [MapiContact](mapicontact/#constructor_2)(string, string, string) | 使用指定的详细信息初始化 `MapiContact` 类的新实例。 |
| [MapiContact](mapicontact/#constructor_3)(string, string, string, string) | 使用指定的详细信息初始化 `MapiContact` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Attachments](../../aspose.email.mapi/mapicontact/attachments/) { get; } | 获取联系人的附件。 |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | 获取或设置项目的计费信息。 |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | 获取或设置项目的纯文本正文。 |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | 获取项目的正文，以 HTML 形式，从 [`BodyRtf`](../mapimessageitembase/bodyrtf/) 转换而来；如果没有 RTF 正文，则为空字符串。 |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | 获取或设置项目的正文（RTF 格式）。 |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | 获取正文的格式：纯文本、HTML 或 RTF。 |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | 获取或设置项目的类别。 |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | 获取或设置与项目关联的公司名称。 |
| [ElectronicAddresses](../../aspose.email.mapi/mapicontact/electronicaddresses/) { get; set; } | 获取或设置联系人的电子邮件地址（最多三个）和传真号码（最多三个）。 |
| [Events](../../aspose.email.mapi/mapicontact/events/) { get; set; } | 获取或设置与联系人关联的日期：生日和纪念日。 |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | 获取邮件服务器上项目的标识符，适用于从服务器获取的项目；否则为 `null`。 |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | 获取或设置项目的消息类，例如电子邮件的 `IPM.Note`。该类决定项目的类型。 |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | 获取或设置项目的里程信息。 |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | 获取项目的命名属性。 |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | 获取命名属性与其存储标签之间的映射关系。 |
| [NameInfo](../../aspose.email.mapi/mapicontact/nameinfo/) { get; set; } | 获取或设置联系人的姓名：名、姓、称谓等。 |
| [OtherFields](../../aspose.email.mapi/mapicontact/otherfields/) { get; set; } | 获取或设置联系人的其他字段：提醒、隐私、日志以及用户自定义字段。 |
| [PersonalInfo](../../aspose.email.mapi/mapicontact/personalinfo/) { get; set; } | 获取或设置联系人的个人详细信息，例如网页、配偶、子女、爱好和备注。 |
| [Photo](../../aspose.email.mapi/mapicontact/photo/) { get; set; } | 获取或设置联系人的照片。 |
| [PhysicalAddresses](../../aspose.email.mapi/mapicontact/physicaladdresses/) { get; set; } | 获取或设置联系人的邮政地址：家庭、工作和其他。其中一个可以标记为邮寄地址。 |
| [ProductId](../../aspose.email.mapi/mapicontact/productid/) { get; set; } | 获取或设置创建该联系人的产品标识符。 |
| [ProfessionalInfo](../../aspose.email.mapi/mapicontact/professionalinfo/) { get; set; } | 获取或设置联系人的职业详细信息：公司、职位、部门、经理等。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | 获取项目的属性流。 |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | 获取或设置项目的收件人。 |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | 获取或设置项目的敏感度：普通、个人、私密或机密。 |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | 获取或设置邮件的主题。 |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | 获取主题的前缀，例如 `RE: ` 或 `FW: `。 |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | 获取项目的子存储。 |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | 获取项目的类型，由其消息类决定。 |
| [Telephones](../../aspose.email.mapi/mapicontact/telephones/) { get; set; } | 获取或设置联系人的电话号码。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard)(Stream) | 从包含 vCard 的流中加载联系人。支持 vCard 2.1 和 3.0 版本。 |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard_3)(string) | 从 vCard 文件加载联系人。支持 vCard 2.1 和 3.0 版本。 |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard_1)(Stream, VCardLoadOptions) | 从包含 vCard 的流中加载联系人。支持 vCard 2.1 和 3.0 版本。 |
| static [FromVCard](../../aspose.email.mapi/mapicontact/fromvcard/#fromvcard_4)(string, VCardLoadOptions) | 从 vCard 文件加载联系人。支持 vCard 2.1 和 3.0 版本。 |
| static [Load](../../aspose.email.mapi/mapicontact/load/#load)(Stream) | 从指定的流中加载 `MapiContact`。 |
| static [Load](../../aspose.email.mapi/mapicontact/load/#load_1)(string) | 从指定的文件中加载 `MapiContact`。 |
| virtual [Dispose](../../aspose.email.mapi/mapimessageitembase/dispose/)() | 释放项目使用的资源。 |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | 通过描述符获取项目的 MAPI 属性。 |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | 获取属性的布尔值。 |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | 获取属性的字节值。 |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | 获取属性的值，作为日期和时间。 |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | 获取属性的值，作为 32 位整数。 |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | 获取属性的值，作为 64 位整数。 |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | 获取属性的值，作为 16 位整数。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [GetUnderlyingMessage](../../aspose.email.mapi/mapicontact/getunderlyingmessage/)() | 检索底层的 MapiMessage 对象。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | 从项目中移除属性，包括其命名属性映射。 |
| [Save](../../aspose.email.mapi/mapicontact/save/#save)(Stream) | 将联系人保存到 vCard 2.1 格式的流中。 |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_3)(string) | 将联系人保存到 vCard 2.1 文件中。 |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_1)(Stream, ContactSaveFormat) | 使用默认选项将联系人保存到指定格式的流中。 |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_2)(Stream, ContactSaveOptions) | 使用指定的选项将联系人保存到流中。 |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_4)(string, ContactSaveFormat) | 使用默认选项将联系人保存到指定格式的文件中。 |
| [Save](../../aspose.email.mapi/mapicontact/save/#save_5)(string, ContactSaveOptions) | 使用指定的选项将联系人保存到文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_2)(Stream, CancellationToken) | 异步将此 `MapiContact` 保存到给定的流中。支持的保存格式为 vCard。 |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_5)(string, CancellationToken) | 异步将此 `MapiContact` 保存到 vCard 文件，使用默认选项。支持的 vCard 版本为 2.1。 |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync)(Stream, ContactSaveFormat, CancellationToken) | 异步将此 `MapiContact` 以 vCard 格式保存到给定的流中。支持的 vCard 版本为 2.1。 |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_1)(Stream, ContactSaveOptions, CancellationToken) | 异步使用指定的保存选项将此 `MapiContact` 保存到给定的流中。支持的保存选项为 [`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/) |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_3)(string, ContactSaveFormat, CancellationToken) | 异步使用默认选项将此 `MapiContact` 保存到指定格式的文件中。支持的保存格式为 vCard。 |
| [SaveAsync](../../aspose.email.mapi/mapicontact/saveasync/#saveasync_4)(string, ContactSaveOptions, CancellationToken) | 异步使用指定的保存选项将此 `MapiContact` 保存到文件中。支持的保存选项为 [`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/) |
| override [SetBodyContent](../../aspose.email.mapi/mapicontact/setbodycontent/#setbodycontent)(string, BodyContentType) | 设置正文的内容。 |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | 以指定格式设置项目的正文，可选压缩。 |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | 以 RTF 格式设置项目的正文，可选压缩。 |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | 设置消息的标志，例如已读或未发送。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | 添加属性，或替换具有相同标签的属性。 |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | 设置项目的 MAPI 属性的值。 |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | 获取属性的字节值。 |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | 如果属性存在，获取属性的值，作为日期和时间。 |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | 如果属性存在，获取属性的值，作为 32 位整数。 |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | 如果属性存在，获取属性的值，作为 64 位整数。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | 如果属性存在，获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | 如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。 |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync_2)(Stream, CancellationToken) | 异步从包含 vCard 的指定流中读取 `MapiContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync_5)(string, CancellationToken) | 异步从指定的 vCard 文件中读取 `MapiContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync)(Stream, VCardLoadOptions, CancellationToken) | 异步从包含 vCard 的指定流中读取 `MapiContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [FromVCardAsync](../../aspose.email.mapi/mapicontact/fromvcardasync/#fromvcardasync_3)(string, VCardLoadOptions, CancellationToken) | 异步从指定的 vCard 文件中读取 `MapiContact`。支持的 vCard 版本为 2.1 和 3.0。 |
| static [LoadAsync](../../aspose.email.mapi/mapicontact/loadasync/#loadasync)(Stream, CancellationToken) | 异步从指定的流中加载 `MapiContact`。 |
| static [LoadAsync](../../aspose.email.mapi/mapicontact/loadasync/#loadasync_1)(string, CancellationToken) | 异步从指定的文件中加载 `MapiContact`。 |

## 备注

此类作为 [`MapiMessage`](../mapimessage/) 的包装器，以简化处理来自 MAPI 属性的联系信息的过程。它提供了更直观的接口，用于访问和操作 MAPI 消息中的联系人数据。

## 示例

以下示例演示如何从 MapiMessage 获取 MapiContact 对象。

[C#]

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

[Visual Basic]

```csharp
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

### 另请参见

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


