---
title: "类 MapiJournal"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiJournal 类。表示 MAPI 日志项"
type: docs
weight: 17380
url: /zh/net/aspose.email.mapi/mapijournal/
---
## MapiJournal class

表示一个 MAPI 日志项。

```csharp
public sealed class MapiJournal : MapiMessageItemBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiJournal](mapijournal/#constructor)() | 初始化 `MapiJournal` 类的新实例。 |
| [MapiJournal](mapijournal/#constructor_1)(string, string, string, string) | 使用指定的详细信息初始化 `MapiJournal` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Attachments](../../aspose.email.mapi/mapimessageitembase/attachments/) { get; } | 获取该项目的附件。 |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | 获取或设置项目的计费信息。 |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | 获取或设置项目的纯文本正文。 |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | 获取项目的正文，以 HTML 形式，从 [`BodyRtf`](../mapimessageitembase/bodyrtf/) 转换而来；如果没有 RTF 正文，则为空字符串。 |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | 获取或设置项目的正文（RTF 格式）。 |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | 获取正文的格式：纯文本、HTML 或 RTF。 |
| [BriefDescription](../../aspose.email.mapi/mapijournal/briefdescription/) { get; set; } | 获取或设置记录活动的简要描述，例如 `Phone call`。 |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | 获取或设置项目的类别。 |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | 获取或设置与项目关联的公司名称。 |
| [Description](../../aspose.email.mapi/mapijournal/description/) { get; set; } | 获取或设置记录活动的扩展描述。 |
| [DocumentStatus](../../aspose.email.mapi/mapijournal/documentstatus/) { get; set; } | 获取或设置文档在活动期间发生的情况：已打印、已保存、已路由或已发布。 |
| [Duration](../../aspose.email.mapi/mapijournal/duration/) { get; } | 获取活动的持续时间：从开始到结束的时间。 |
| [EndTime](../../aspose.email.mapi/mapijournal/endtime/) { get; set; } | 获取或设置活动结束的时间。 |
| [Flags](../../aspose.email.mapi/mapijournal/flags/) { get; set; } | 获取或设置日志条目的标志。 |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | 获取邮件服务器上项目的标识符，适用于从服务器获取的项目；否则为 `null`。 |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | 获取或设置项目的消息类，例如电子邮件的 `IPM.Note`。该类决定项目的类型。 |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | 获取或设置项目的里程信息。 |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | 获取项目的命名属性。 |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | 获取命名属性与其存储标签之间的映射关系。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | 获取项目的属性流。 |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | 获取或设置项目的收件人。 |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | 获取或设置项目的敏感度：普通、个人、私密或机密。 |
| [StartTime](../../aspose.email.mapi/mapijournal/starttime/) { get; set; } | 获取或设置活动开始的时间。 |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | 获取或设置邮件的主题。 |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | 获取主题的前缀，例如 `RE: ` 或 `FW: `。 |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | 获取项目的子存储。 |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | 获取项目的类型，由其消息类决定。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Load](../../aspose.email.mapi/mapijournal/load/#load)(Stream) | 从指定的流加载 `MapiJournal`。 |
| static [Load](../../aspose.email.mapi/mapijournal/load/#load_1)(string) | 从指定的文件加载 `MapiJournal`。 |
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
| [GetUnderlyingMessage](../../aspose.email.mapi/mapijournal/getunderlyingmessage/)() | 检索底层的 MapiMessage 对象。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | 从项目中移除属性，包括其命名属性映射。 |
| [Save](../../aspose.email.mapi/mapijournal/save/#save)(Stream) | 以 MSG 格式将日志条目保存到流中。 |
| [Save](../../aspose.email.mapi/mapijournal/save/#save_1)(string) | 以 MSG 格式将日志条目保存到文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapijournal/saveasync/#saveasync)(Stream, CancellationToken) | 异步保存指定的流。 |
| [SaveAsync](../../aspose.email.mapi/mapijournal/saveasync/#saveasync_1)(string, CancellationToken) | 异步保存指定的文件名。 |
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
| static [LoadAsync](../../aspose.email.mapi/mapijournal/loadasync/#loadasync)(Stream, CancellationToken) | 异步从指定的流加载 `MapiJournal`。 |
| static [LoadAsync](../../aspose.email.mapi/mapijournal/loadasync/#loadasync_1)(string, CancellationToken) | 异步从指定的文件加载 `MapiJournal`。 |

## 备注

此类作为 [`MapiMessage`](../mapimessage/) 的包装器，以简化从 MAPI 属性处理日志信息的过程。它提供了更直观的接口来访问和操作 MAPI 消息中的日志数据。

## 示例

以下示例演示如何从 [`MapiMessage`](../mapimessage/) 获取 `MapiJournal` 对象。

[C#]

```csharp
var msg = MapiMessage.Load("journal.msg");

// 检查加载的消息是否为受支持的日志类型
if (msg.SupportedType == MapiItemType.Journal)
{
    // 将 MAPI 消息转换为 MapiJournal 对象
    var mapiJournal = (MapiJournal)msg.ToMapiMessageItem();
    
    // 显示一些日志信息
    Console.WriteLine(mapiJournal.StartTime);
    Console.WriteLine(mapiJournal.Description);           
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("journal.msg")

' Check if the loaded message is a supported journal type
If msg.SupportedType = MapiItemType.Journal Then
    ' Convert the MAPI message to a MapiJournal object
    Dim mapiJournal = DirectCast(msg.ToMapiMessageItem(), MapiJournal)
    
    ' Display some journal info
    Console.WriteLine(mapiJournal.StartTime)
    Console.WriteLine(mapiJournal.Description)
End If
```

### 另请参见

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


