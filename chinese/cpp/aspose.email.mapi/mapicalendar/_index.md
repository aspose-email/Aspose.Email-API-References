---
title: "Aspose::Email::Mapi::MapiCalendar 类"
linktitle: "MapiCalendar"
articleTitle: "MapiCalendar"
second_title: "Aspose.Email for C++"
description: "表示一个 MAPI 日历项。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapicalendar/
---

## MapiCalendar class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

表示一个 MAPI 日历项。

此类充当 MapiMessage 的包装器，以简化从 MAPI 属性处理日历信息的过程。它提供了更直观的接口，用于在 MAPI 消息中访问和操作日历数据。

以下示例演示如何从 MapiMessage 获取 MapiCalendar 对象。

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

```vb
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

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendar (8 overloads)](./mapicalendar/) | 初始化 MapiCalendar 类的新实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | 将任务对象转换为 MAPI 消息 |
| [Dispose](./dispose/) | 释放所有资源。 |
| [get_AppointmentCounterProposal](./get_appointmentcounterproposal/) | 获取一个值，指示 Meeting Response 对象是否为反提议。 |
| [get_Attachments](./get_attachments/) | 获取附件集合。 |
| [get_Attendees](./get_attendees/) | 获取与会者 |
| [get_AuxiliaryFlags](./get_auxiliaryflags/) | 获取辅助状态 |
| [get_BusyStatus](./get_busystatus/) | 获取忙碌状态 |
| [get_ClientIntent](./get_clientintent/) | 获取用户对该 Meeting 对象所采取的操作。 |
| [get_EndDate](./get_enddate/) | 获取事件的结束日期和时间。如果未设置日期，则返回 DateTime 的默认值。 |
| [get_EndDateTimeZone](./get_enddatetimezone/) | 获取指示 EndDate 属性时区的时区信息 |
| [get_IsAllDay](./get_isallday/) | 获取指示事件是否为全天事件的值 |
| [get_KeyWords](./get_keywords/) | 获取日历对象的类别 |
| [get_Location](./get_location/) | 获取事件的位置 |
| [get_Organizer](./get_organizer/) | 获取组织者。 |
| [get_Recurrence](./get_recurrence/) | 获取重复属性 |
| [get_ReminderDelta](./get_reminderdelta/) | 获取提醒首次逾期时间与 Calendar 对象开始时间之间的间隔（以分钟为单位） |
| [get_ReminderFileParameter](./get_reminderfileparameter/) | 指定当提醒逾期时客户端应播放的声音的完整路径。 |
| [get_ReminderSet](./get_reminderset/) | 获取指示对象上是否设置了提醒的值 |
| [get_Sequence](./get_sequence/) | 获取序列号 |
| [get_StartDate](./get_startdate/) | 获取事件的开始日期和时间。如果日期未设置，则返回 DateTime 的默认值。 |
| [get_StartDateTimeZone](./get_startdatetimezone/) | 获取指示 StartDate 属性时区的时区信息 |
| [get_State](./get_state/) | 获取日历对象的状态 |
| [get_Uid](./get_uid/) | 获取唯一标识符 |
| [GetUnderlyingMessage](./getunderlyingmessage/) | 检索底层的 MapiMessage 对象。 |
| [Save (6 overloads)](./save/) | 使用默认保存选项将日历对象保存为 iCalendar 格式的文件 |
| [set_AppointmentCounterProposal](./set_appointmentcounterproposal/) | 设置指示 Meeting Response 对象是否为反提案的值。 |
| [set_Attendees](./set_attendees/) | 设置与会者 |
| [set_AuxiliaryFlags](./set_auxiliaryflags/) | 设置辅助状态 |
| [set_BusyStatus](./set_busystatus/) | 设置忙碌状态 |
| [set_ClientIntent](./set_clientintent/) | 设置用户对该 Meeting 对象已执行的操作。 |
| [set_EndDate](./set_enddate/) | 设置事件的结束日期和时间。如果日期未设置，则返回 DateTime 的默认值。 |
| [set_EndDateTimeZone](./set_enddatetimezone/) | 设置指示 EndDate 属性时区的时区信息 |
| [set_IsAllDay](./set_isallday/) | 设置指示事件是否为全天事件的值 |
| [set_KeyWords](./set_keywords/) | 设置日历对象的类别 |
| [set_Location](./set_location/) | 设置事件的位置 |
| [set_Organizer](./set_organizer/) | 设置组织者。 |
| [set_Recurrence](./set_recurrence/) | 设置重复属性 |
| [set_ReminderDelta](./set_reminderdelta/) | 设置提醒首次逾期时间与 Calendar 对象开始时间之间的间隔（以分钟为单位） |
| [set_ReminderFileParameter](./set_reminderfileparameter/) | 指定当提醒逾期时客户端应播放的声音的完整路径。 |
| [set_ReminderSet](./set_reminderset/) | 设置一个值，指示对象上是否已设置提醒 |
| [set_Sequence](./set_sequence/) | 设置序列号 |
| [set_StartDate](./set_startdate/) | 设置事件的开始日期和时间。如果未设置日期，则返回 DateTime 的默认值。 |
| [set_StartDateTimeZone](./set_startdatetimezone/) | 设置时区信息，以指示 StartDate 属性的时区 |
| [set_State](./set_state/) | 设置日历对象的状态 |
| [set_Uid](./set_uid/) | 获取唯一标识符 |
| [SetStateForced](./setstateforced/) | 设置日历对象的状态，覆盖任何默认行为。 |
| [ToIcalendar](./toicalendar/) | 将此 MapiCalendar 转换为 CalendarObject |

