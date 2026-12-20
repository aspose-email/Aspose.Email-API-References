---
title: "类 MapiCalendar"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendar 类。表示 Outlook 日历项——约会或会议"
type: docs
weight: 16820
url: /zh/net/aspose.email.mapi/mapicalendar/
---
## MapiCalendar class

表示 Outlook 日历项：约会或会议。

```csharp
public sealed class MapiCalendar : MapiMessageItemBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendar](mapicalendar/#constructor)() | 初始化 `MapiCalendar` 类的新实例。 |
| [MapiCalendar](mapicalendar/#constructor_1)(string, string, string, DateTime, DateTime) | 初始化表示约会的 `MapiCalendar` 类的新实例。 |
| [MapiCalendar](mapicalendar/#constructor_2)(string, string, string, DateTime, DateTime, MapiElectronicAddress, MapiRecipientCollection) | 初始化表示会议的 `MapiCalendar` 类的新实例。 |
| [MapiCalendar](mapicalendar/#constructor_3)(string, string, string, DateTime, DateTime, string, MapiRecipientCollection) | 初始化表示会议的 `MapiCalendar` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AppointmentCounterProposal](../../aspose.email.mapi/mapicalendar/appointmentcounterproposal/) { get; set; } | 获取或设置一个值，指示会议响应是否为会议提出新的时间。 |
| [Attachments](../../aspose.email.mapi/mapicalendar/attachments/) { get; } | 获取日历项的附件。 |
| [Attendees](../../aspose.email.mapi/mapicalendar/attendees/) { get; set; } | 获取或设置会议的与会者。 |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | 获取或设置项目的计费信息。 |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | 获取或设置项目的纯文本正文。 |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | 获取项目的正文，以 HTML 形式，从 [`BodyRtf`](../mapimessageitembase/bodyrtf/) 转换而来；如果没有 RTF 正文，则为空字符串。 |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | 获取或设置项目的正文（RTF 格式）。 |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | 获取正文的格式：纯文本、HTML 或 RTF。 |
| [BusyStatus](../../aspose.email.mapi/mapicalendar/busystatus/) { get; set; } | 获取或设置事件在日历中的时间显示方式：空闲、暂定、忙碌或外出。 |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | 获取或设置项目的类别。 |
| [ClientIntent](../../aspose.email.mapi/mapicalendar/clientintent/) { get; set; } | 获取或设置用户对会议所采取的操作。 |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | 获取或设置与项目关联的公司名称。 |
| [EndDate](../../aspose.email.mapi/mapicalendar/enddate/) { get; set; } | 获取或设置事件的结束日期和时间。如果未设置日期，则返回 `DateTime.MinValue`。 |
| [EndDateTimeZone](../../aspose.email.mapi/mapicalendar/enddatetimezone/) { get; set; } | 获取或设置 [`EndDate`](./enddate/) 的时区。 |
| [IsAllDay](../../aspose.email.mapi/mapicalendar/isallday/) { get; set; } | 获取或设置指示事件是否持续整天的值。 |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | 获取邮件服务器上项目的标识符，适用于从服务器获取的项目；否则为 `null`。 |
| [KeyWords](../../aspose.email.mapi/mapicalendar/keywords/) { get; set; } | 获取或设置日历项的类别。 |
| [Location](../../aspose.email.mapi/mapicalendar/location/) { get; set; } | 获取或设置事件的位置。 |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | 获取或设置项目的消息类，例如电子邮件的 `IPM.Note`。该类决定项目的类型。 |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | 获取或设置项目的里程信息。 |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | 获取项目的命名属性。 |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | 获取命名属性与其存储标签之间的映射关系。 |
| [Organizer](../../aspose.email.mapi/mapicalendar/organizer/) { get; set; } | 获取或设置会议的组织者。 |
| [ProductId](../../aspose.email.mapi/mapicalendar/productid/) { get; set; } | 获取或设置创建日历项的产品标识符。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | 获取项目的属性流。 |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | 获取或设置项目的收件人。 |
| [Recurrence](../../aspose.email.mapi/mapicalendar/recurrence/) { get; set; } | 获取或设置事件的重复模式；单个事件使用 `null`。 |
| [ReminderDelta](../../aspose.email.mapi/mapicalendar/reminderdelta/) { get; set; } | 获取或设置事件开始前多少分钟触发提醒。 |
| [ReminderFileParameter](../../aspose.email.mapi/mapicalendar/reminderfileparameter/) { get; set; } | 获取或设置提醒到期时播放的声音文件的完整路径。 |
| [ReminderSet](../../aspose.email.mapi/mapicalendar/reminderset/) { get; set; } | 获取或设置指示是否已设置提醒的值。 |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | 获取或设置项目的敏感度：普通、个人、私密或机密。 |
| [Sequence](../../aspose.email.mapi/mapicalendar/sequence/) { get; set; } | 获取或设置会议的序列号，每次组织者发送更新时递增。 |
| [StartDate](../../aspose.email.mapi/mapicalendar/startdate/) { get; set; } | 获取或设置事件的开始日期和时间。如果未设置日期，则返回 `DateTime.MinValue`。 |
| [StartDateTimeZone](../../aspose.email.mapi/mapicalendar/startdatetimezone/) { get; set; } | 获取或设置 [`StartDate`](./startdate/) 的时区。 |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | 获取或设置邮件的主题。 |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | 获取主题的前缀，例如 `RE: ` 或 `FW: `。 |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | 获取项目的子存储。 |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | 获取项目的类型，由其消息类决定。 |
| [Uid](../../aspose.email.mapi/mapicalendar/uid/) { get; set; } | 获取或设置事件的唯一标识符，用于关联会议请求、其更新和响应。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics)(Stream) | 从指定的流创建 `MapiCalendar` 实例。 |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics_2)(string) | 从指定的 .ics 文件创建 `MapiCalendar` 实例。 |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics_1)(Stream, bool) | 从指定的流创建 `MapiCalendar` 实例。 |
| static [FromIcs](../../aspose.email.mapi/mapicalendar/fromics/#fromics_3)(string, bool) | 从指定的 .ics 文件创建 `MapiCalendar` 实例。 |
| static [Load](../../aspose.email.mapi/mapicalendar/load/#load)(Stream) | 从指定的流加载 `MapiCalendar`。 |
| static [Load](../../aspose.email.mapi/mapicalendar/load/#load_1)(string) | 从指定的文件加载 `MapiCalendar`。 |
| override [Dispose](../../aspose.email.mapi/mapicalendar/dispose/)() | 释放日历项使用的所有资源。 |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | 通过描述符获取项目的 MAPI 属性。 |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | 获取属性的布尔值。 |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | 获取属性的字节值。 |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | 获取属性的值，作为日期和时间。 |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | 获取属性的值，作为 32 位整数。 |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | 获取属性的值，作为 64 位整数。 |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | 获取属性的值，作为 16 位整数。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [GetUnderlyingMessage](../../aspose.email.mapi/mapicalendar/getunderlyingmessage/)() | 检索底层的 MapiMessage 对象。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | 从项目中移除属性，包括其命名属性映射。 |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save)(Stream) | 使用默认选项将日历项保存到 iCalendar 格式的流中。 |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_3)(string) | 使用默认选项将日历项保存到 iCalendar（.ics）文件中。 |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_1)(Stream, AppointmentSaveFormat) | 使用默认选项将日历项保存到指定格式的流中。 |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_2)(Stream, MapiCalendarSaveOptions) | 使用指定的选项将日历项保存到流中。 |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_4)(string, AppointmentSaveFormat) | 使用默认选项将日历项保存到指定格式的文件中。 |
| [Save](../../aspose.email.mapi/mapicalendar/save/#save_5)(string, MapiCalendarSaveOptions) | 将日历项保存到具有指定选项的文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_2)(Stream, CancellationToken) | 异步地使用默认保存选项将日历对象以 iCalendar 格式保存到文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_5)(string, CancellationToken) | 异步地使用默认保存选项将日历对象以 iCalendar 格式保存到文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync)(Stream, AppointmentSaveFormat, CancellationToken) | 异步地使用默认保存选项将日历对象以指定格式保存到流中。 |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_1)(Stream, MapiCalendarSaveOptions, CancellationToken) | 异步地使用指定的保存选项将日历保存到流中。 |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_3)(string, AppointmentSaveFormat, CancellationToken) | 异步地使用默认保存选项将日历对象以指定格式保存到文件中。 |
| [SaveAsync](../../aspose.email.mapi/mapicalendar/saveasync/#saveasync_4)(string, MapiCalendarSaveOptions, CancellationToken) | 异步地使用指定的保存选项将日历保存到文件中。 |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | 以指定格式设置项目的正文。 |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | 以指定格式设置项目的正文，可选压缩。 |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | 以 RTF 格式设置项目的正文，可选压缩。 |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | 设置消息的标志，例如已读或未发送。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | 添加属性，或替换具有相同标签的属性。 |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | 设置项目的 MAPI 属性的值。 |
| [SetStateForced](../../aspose.email.mapi/mapicalendar/setstateforced/)(MapiCalendarState) | 设置日历对象的状态，覆盖任何默认行为。 |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | 获取属性的字节值。 |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | 如果属性存在，获取属性的值，作为日期和时间。 |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | 如果属性存在，获取属性的值，作为 32 位整数。 |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | 如果属性存在，获取属性的值，作为 64 位整数。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | 如果属性存在，获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | 如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。 |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync_1)(Stream, CancellationToken) | 异步地从指定的流创建 `MapiCalendar` 的实例。 |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync_3)(string, CancellationToken) | 异步地从指定的 .ics 文件创建 `MapiCalendar` 的实例。 |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync)(Stream, bool, CancellationToken) | 异步地从指定的流创建 `MapiCalendar` 的实例。 |
| static [FromIcsAsync](../../aspose.email.mapi/mapicalendar/fromicsasync/#fromicsasync_2)(string, bool, CancellationToken) | 异步地从指定的 .ics 文件创建 `MapiCalendar` 的实例。 |
| static [LoadAsync](../../aspose.email.mapi/mapicalendar/loadasync/#loadasync)(Stream, CancellationToken) | 异步地从指定的流加载 `MapiCalendar`。 |
| static [LoadAsync](../../aspose.email.mapi/mapicalendar/loadasync/#loadasync_1)(string, CancellationToken) | 异步地从指定的文件加载 `MapiCalendar`。 |

## 备注

此类充当 [`MapiMessage`](../mapimessage/) 的包装器，以简化从 MAPI 属性处理日历信息的过程。它提供了更直观的接口来访问和操作 MAPI 消息中的日历数据。

## 示例

以下示例演示如何从 [`MapiMessage`](../mapimessage/) 获取 `MapiCalendar` 对象。

[C#]

```csharp
var msg = MapiMessage.Load("calendar.msg");

// 检查加载的消息是否为受支持的日历类型
if (msg.SupportedType == MapiItemType.Calendar)
{
    // 将 MAPI 消息转换为 MapiCalendar 对象
    var mapiCalendar = (MapiCalendar)msg.ToMapiMessageItem();
    
    // 显示一些日历信息
    Console.WriteLine(mapiCalendar.Subject);
    Console.WriteLine(mapiCalendar.StartDate);
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("calendar.msg")

' Check if the loaded message is a supported calendar type
If msg.SupportedType = MapiItemType.Calendar Then
    ' Convert the MAPI message to a MapiCalendar object
    Dim mapiCalendar = DirectCast(msg.ToMapiMessageItem(), MapiCalendar)
    
    ' Display some calendar info
    Console.WriteLine(mapiCalendar.Subject)
    Console.WriteLine(mapiCalendar.StartDate)
End If
```

### 另请参见

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


