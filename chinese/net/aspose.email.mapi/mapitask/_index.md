---
title: "类 MapiTask"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiTask 类。表示一个 MAPI 任务项"
type: docs
weight: 17630
url: /zh/net/aspose.email.mapi/mapitask/
---
## MapiTask class

表示一个 MAPI 任务项。

```csharp
public class MapiTask : MapiMessageItemBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiTask](mapitask/#constructor)() | 初始化 `MapiTask` 类的新实例。 |
| [MapiTask](mapitask/#constructor_1)(string, string, DateTime, DateTime) | 使用主题、正文和日期初始化 `MapiTask` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AcceptanceState](../../aspose.email.mapi/mapitask/acceptancestate/) { get; set; } | 获取或设置受让人是否已接受或拒绝任务。 |
| [ActualEffort](../../aspose.email.mapi/mapitask/actualeffort/) { get; set; } | 获取或设置实际在任务上花费的时间（分钟）。 |
| [Attachments](../../aspose.email.mapi/mapitask/attachments/) { get; } | 获取任务的附件。 |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | 获取或设置项目的计费信息。 |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | 获取或设置项目的纯文本正文。 |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | 获取项目的正文，以 HTML 形式，从 [`BodyRtf`](../mapimessageitembase/bodyrtf/) 转换而来；如果没有 RTF 正文，则为空字符串。 |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | 获取或设置项目的正文（RTF 格式）。 |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | 获取正文的格式：纯文本、HTML 或 RTF。 |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | 获取或设置项目的类别。 |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | 获取或设置与项目关联的公司名称。 |
| [DateCompleted](../../aspose.email.mapi/mapitask/datecompleted/) { get; set; } | 获取或设置任务工作完成的日期。 |
| [DueDate](../../aspose.email.mapi/mapitask/duedate/) { get; set; } | 获取或设置任务的截止日期。 |
| [EstimatedEffort](../../aspose.email.mapi/mapitask/estimatedeffort/) { get; set; } | 获取或设置任务预期的工作时间（分钟）。 |
| [Flags](../../aspose.email.mapi/mapitask/flags/) { get; } | 获取任务的标志，例如完成或循环。 |
| [History](../../aspose.email.mapi/mapitask/history/) { get; set; } | 获取或设置对任务所做的最后更改。 |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | 获取邮件服务器上项目的标识符，适用于从服务器获取的项目；否则为 `null`。 |
| [LastUpdate](../../aspose.email.mapi/mapitask/lastupdate/) { get; set; } | 获取或设置对任务所做的最后更改的日期和时间。 |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | 获取或设置项目的消息类，例如电子邮件的 `IPM.Note`。该类决定项目的类型。 |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | 获取或设置项目的里程信息。 |
| [Mode](../../aspose.email.mapi/mapitask/mode/) { get; set; } | 获取或设置任务的分配状态。 |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | 获取项目的命名属性。 |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | 获取命名属性与其存储标签之间的映射关系。 |
| [PercentComplete](../../aspose.email.mapi/mapitask/percentcomplete/) { get; set; } | 获取或设置任务的进度，范围为 0 到 100%。 |
| [Priority](../../aspose.email.mapi/mapitask/priority/) { get; set; } | 获取或设置任务的优先级。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | 获取项目的属性流。 |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | 获取或设置项目的收件人。 |
| [Recurrence](../../aspose.email.mapi/mapitask/recurrence/) { get; set; } | 获取或设置任务的重复模式；单个任务时为 `null`。 |
| [ReminderFileParameter](../../aspose.email.mapi/mapitask/reminderfileparameter/) { get; set; } | 获取或设置提醒到期时播放的声音文件的完整路径。 |
| [ReminderSet](../../aspose.email.mapi/mapitask/reminderset/) { get; set; } | 获取或设置指示是否已设置提醒的值。 |
| [ReminderTime](../../aspose.email.mapi/mapitask/remindertime/) { get; set; } | 获取或设置提醒的日期和时间。 |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | 获取或设置项目的敏感度：普通、个人、私密或机密。 |
| [StartDate](../../aspose.email.mapi/mapitask/startdate/) { get; set; } | 获取或设置任务工作开始的日期。 |
| [State](../../aspose.email.mapi/mapitask/state/) { get; set; } | 获取或设置任务的分配状态。 |
| [Status](../../aspose.email.mapi/mapitask/status/) { get; set; } | 获取或设置任务的进度状态：未开始、进行中、已完成等。 |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | 获取或设置邮件的主题。 |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | 获取主题的前缀，例如 `RE: ` 或 `FW: `。 |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | 获取项目的子存储。 |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | 获取项目的类型，由其消息类决定。 |
| [Users](../../aspose.email.mapi/mapitask/users/) { get; set; } | 获取或设置任务涉及的人员：所有者、指派者、委托者等。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo)(Stream) | 从包含 iCalendar VTODO 的流加载任务。 |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo_2)(string) | 从带有 VTODO 的 iCalendar (.ics) 文件加载任务。 |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo_1)(Stream, bool) | 从包含 iCalendar VTODO 的流加载任务，可选地检测编码。 |
| static [FromVTodo](../../aspose.email.mapi/mapitask/fromvtodo/#fromvtodo_3)(string, bool) | 从带有 VTODO 的 iCalendar (.ics) 文件加载任务，可选地检测编码。 |
| static [Load](../../aspose.email.mapi/mapitask/load/#load)(Stream) | 从指定的流加载 `MapiTask`。 |
| static [Load](../../aspose.email.mapi/mapitask/load/#load_1)(string) | 从指定的文件加载 `MapiTask`。 |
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
| [GetUnderlyingMessage](../../aspose.email.mapi/mapitask/getunderlyingmessage/)() | 检索底层的 MapiMessage 对象。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | 从项目中移除属性，包括其命名属性映射。 |
| [Save](../../aspose.email.mapi/mapitask/save/#save)(Stream) | 将此 `MapiTask` 保存到给定的流。 |
| [Save](../../aspose.email.mapi/mapitask/save/#save_2)(string) | 将此 `MapiTask` 保存到给定的文件。 |
| [Save](../../aspose.email.mapi/mapitask/save/#save_1)(Stream, TaskSaveFormat) | 以指定格式将任务保存到流中。仅支持 MSG。 |
| [Save](../../aspose.email.mapi/mapitask/save/#save_3)(string, TaskSaveFormat) | 以指定格式将任务保存到文件中。仅支持 MSG。 |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync_1)(Stream, CancellationToken) | 异步将此 `MapiTask` 保存到给定的流。支持的保存格式为 MSG。 |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync_3)(string, CancellationToken) | 异步将此 `MapiTask` 保存到文件中。支持的保存格式为 MSG。 |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync)(Stream, TaskSaveFormat, CancellationToken) | 异步使用指定格式将此 `MapiTask` 保存到给定的流。支持的保存格式为 MSG。 |
| [SaveAsync](../../aspose.email.mapi/mapitask/saveasync/#saveasync_2)(string, TaskSaveFormat, CancellationToken) | 异步使用指定格式将此 `MapiTask` 保存到文件中。支持的保存格式为 MSG。 |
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
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync_1)(Stream, CancellationToken) | 异步地从指定的流创建 MapiTask 实例。 |
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync_3)(string, CancellationToken) | 异步地从指定的 .ics 文件创建 MapiTask 实例。 |
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync)(Stream, bool, CancellationToken) | 异步地从指定的流创建 MapiTask 实例。 |
| static [FromVTodoAsync](../../aspose.email.mapi/mapitask/fromvtodoasync/#fromvtodoasync_2)(string, bool, CancellationToken) | 异步地从指定的 .ics 文件创建 MapiTask 实例。 |
| static [LoadAsync](../../aspose.email.mapi/mapitask/loadasync/#loadasync)(Stream, CancellationToken) | 异步地从指定的流加载 `MapiTask`。 |
| static [LoadAsync](../../aspose.email.mapi/mapitask/loadasync/#loadasync_1)(string, CancellationToken) | 异步地从指定的文件加载 `MapiTask`。 |

## 备注

此类作为 [`MapiMessage`](../mapimessage/) 的包装器，以简化从 MAPI 属性处理任务信息的过程。它提供了更直观的接口，用于访问和操作 MAPI 消息中的任务数据。

## 示例

以下示例演示如何从 [`MapiMessage`](../mapimessage/) 获取 `MapiTask` 对象。

[C#]

```csharp
var msg = MapiMessage.Load("task.msg");

// 检查加载的消息是否为受支持的任务类型
if (msg.SupportedType == MapiItemType.Task)
{
    // 将 MAPI 消息转换为 MapiTask 对象
    var mapiTask = (MapiTask)msg.ToMapiMessageItem();
    
    // 显示一些任务信息
    Console.WriteLine(mapiTask.Subject);
    Console.WriteLine(mapiTask.DueDate);
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("task.msg")

' Check if the loaded message is a supported task type
If msg.SupportedType = MapiItemType.Task Then
    ' Convert the MAPI message to a MapiTask object
    Dim mapiTask = DirectCast(msg.ToMapiMessageItem(), MapiTask)
    
    ' Display some task info
    Console.WriteLine(mapiTask.Subject)
    Console.WriteLine(mapiTask.DueDate)
End If
```

### 另请参见

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


