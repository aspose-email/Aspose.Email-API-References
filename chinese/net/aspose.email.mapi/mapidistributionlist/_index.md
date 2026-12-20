---
title: "类 MapiDistributionList"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiDistributionList 类。表示 MAPI 通讯组列表项"
type: docs
weight: 17300
url: /zh/net/aspose.email.mapi/mapidistributionlist/
---
## MapiDistributionList class

表示一个 MAPI 通讯组项。

```csharp
public sealed class MapiDistributionList : MapiMessageItemBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiDistributionList](mapidistributionlist/#constructor)() | 初始化 `MapiDistributionList` 类的新实例。 |
| [MapiDistributionList](mapidistributionlist/#constructor_1)(string, MapiDistributionListMemberCollection) | 使用名称和成员初始化 `MapiDistributionList` 类的新实例。 |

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
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | 获取或设置与项目关联的公司名称。 |
| [DisplayName](../../aspose.email.mapi/mapidistributionlist/displayname/) { get; set; } | 获取或设置通讯组列表的名称。 |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | 获取邮件服务器上项目的标识符，适用于从服务器获取的项目；否则为 `null`。 |
| [Members](../../aspose.email.mapi/mapidistributionlist/members/) { get; } | 获取通讯组列表的成员。 |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | 获取或设置项目的消息类，例如电子邮件的 `IPM.Note`。该类决定项目的类型。 |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | 获取或设置项目的里程信息。 |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | 获取项目的命名属性。 |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | 获取命名属性与其存储标签之间的映射关系。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | 获取项目的属性流。 |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | 获取或设置项目的收件人。 |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | 获取或设置项目的敏感度：普通、个人、私密或机密。 |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | 获取或设置邮件的主题。 |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | 获取主题的前缀，例如 `RE: ` 或 `FW: `。 |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | 获取项目的子存储。 |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | 获取项目的类型，由其消息类决定。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromVCF](../../aspose.email.mapi/mapidistributionlist/fromvcf/#fromvcf)(Stream) | 从包含成员联系人的 vCard 流加载通讯组列表。 |
| static [FromVCF](../../aspose.email.mapi/mapidistributionlist/fromvcf/#fromvcf_1)(string) | 从包含成员联系人的 vCard（.vcf）文件加载通讯组列表。 |
| static [Load](../../aspose.email.mapi/mapidistributionlist/load/#load)(Stream) | 从指定的流加载 `MapiDistributionList`。 |
| static [Load](../../aspose.email.mapi/mapidistributionlist/load/#load_1)(string) | 从指定的文件加载 `MapiDistributionList`。 |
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
| [GetUnderlyingMessage](../../aspose.email.mapi/mapidistributionlist/getunderlyingmessage/)() | 检索底层的 MapiMessage 对象。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | 从项目中移除属性，包括其命名属性映射。 |
| [Save](../../aspose.email.mapi/mapidistributionlist/save/#save)(Stream) | 以 MSG 格式将分发列表保存到流中。 |
| [Save](../../aspose.email.mapi/mapidistributionlist/save/#save_2)(string) | 以 MSG 格式将分发列表保存到文件中。 |
| [Save](../../aspose.email.mapi/mapidistributionlist/save/#save_1)(Stream, MapiDistributionListSaveOptions) | 使用指定的选项将分发列表保存到流中。 |
| [Save](../../aspose.email.mapi/mapidistributionlist/save/#save_3)(string, MapiDistributionListSaveOptions) | 使用指定的选项将分发列表保存到文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapidistributionlist/saveasync/#saveasync_1)(Stream, CancellationToken) | 异步保存指定的流。 |
| [SaveAsync](../../aspose.email.mapi/mapidistributionlist/saveasync/#saveasync_3)(string, CancellationToken) | 异步保存指定的文件名。 |
| [SaveAsync](../../aspose.email.mapi/mapidistributionlist/saveasync/#saveasync)(Stream, MapiDistributionListSaveOptions, CancellationToken) | 异步保存指定的流。 |
| [SaveAsync](../../aspose.email.mapi/mapidistributionlist/saveasync/#saveasync_2)(string, MapiDistributionListSaveOptions, CancellationToken) | 异步保存指定的文件名。 |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | 以指定格式设置项目的正文。 |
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
| static [FromVCFAsync](../../aspose.email.mapi/mapidistributionlist/fromvcfasync/#fromvcfasync)(Stream, CancellationToken) | 异步从 VCF 流加载 MapiDistributionList。 |
| static [FromVCFAsync](../../aspose.email.mapi/mapidistributionlist/fromvcfasync/#fromvcfasync_1)(string, CancellationToken) | 异步从 VCF 文件加载 MapiDistributionList。 |
| static [LoadAsync](../../aspose.email.mapi/mapidistributionlist/loadasync/#loadasync)(Stream, CancellationToken) | 异步从指定的流加载 `MapiDistributionList`。 |
| static [LoadAsync](../../aspose.email.mapi/mapidistributionlist/loadasync/#loadasync_1)(string, CancellationToken) | 异步从指定的文件加载 `MapiDistributionList`。 |

## 备注

此类充当 [`MapiMessage`](../mapimessage/) 的包装器，以简化从 MAPI 属性处理分发列表信息的过程。它提供了更直观的接口，用于在 MAPI 消息中访问和操作分发列表数据。

## 示例

以下示例演示如何从 [`MapiMessage`](../mapimessage/) 获取 `MapiDistributionList` 对象。

[C#]

```csharp
var msg = MapiMessage.Load("distributionList.msg");

// 检查加载的消息是否为受支持的分发列表类型
if (msg.SupportedType == MapiItemType.DistList)
{
    // 将 MAPI 消息转换为 MapiDistributionList 对象
    var mapiDistributionList = (MapiDistributionList)msg.ToMapiMessageItem();
    
    // 显示一些分发列表信息
    Console.WriteLine(mapiDistributionList.DisplayName);
    Console.WriteLine(mapiDistributionList.Members.Count);
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("distributionList.msg")

' Check if the loaded message is a supported distribution list type
If msg.SupportedType = MapiItemType.DistList Then
    ' Convert the MAPI message to a MapiDistributionList object
    Dim mapiDistributionList = DirectCast(msg.ToMapiMessageItem(), MapiDistributionList)
    
    ' Display some distribution list info
    Console.WriteLine(mapiDistributionList.DisplayName)
    Console.WriteLine(mapiDistributionList.Members.Count)
End If
```

### 另请参见

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


