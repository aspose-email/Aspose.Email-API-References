---
title: "Aspose::Email::Mapi::MapiTask 类"
linktitle: "MapiTask"
articleTitle: "MapiTask"
second_title: "Aspose.Email for C++"
description: "表示一个 MAPI 任务项目。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapitask/
---

## MapiTask class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

表示一个 MAPI 任务项目。

此类充当 MapiMessage 的包装器，以简化从 MAPI 属性处理任务信息的过程。它提供了更直观的接口，用于访问和操作 MAPI 消息中的任务数据。

以下示例演示如何从 MapiMessage 获取 MapiTask 对象。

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

```vb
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

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiTask (3 overloads)](./mapitask/) | 初始化 MapiTask 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | 将任务对象转换为 MAPI 消息 |
| [FromVTodo (4 overloads)](./fromvtodo/) | 从指定的流创建 MapiTask 的实例。 |
| [get_AcceptanceState](./get_acceptancestate/) | 获取任务的接受状态。 |
| [get_ActualEffort](./get_actualeffort/) | 获取用户实际在任务上工作花费的分钟数。 |
| [get_Attachments](./get_attachments/) | 获取附件集合。 |
| [get_DateCompleted](./get_datecompleted/) | 获取用户完成任务工作的日期。 |
| [get_DueDate](./get_duedate/) | 获取用户期望完成任务工作的日期。 |
| [get_EstimatedEffort](./get_estimatedeffort/) | 获取用户预期在任务上工作的分钟数。 |
| [get_Flags](./get_flags/) | 获取 Task 对象的指示标志。 |
| [get_History](./get_history/) | 获取对 Task 对象最近所做更改的类型。 |
| [get_LastUpdate](./get_lastupdate/) | 获取对 Task 对象所做的最近一次更改的日期和时间。 |
| [get_Mode](./get_mode/) | 获取 Task 对象的分配状态。 |
| [get_PercentComplete](./get_percentcomplete/) | 获取用户在任务上取得的进度。 |
| [get_Priority](./get_priority/) | 获取 Task 对象的当前优先级。 |
| [get_Recurrence](./get_recurrence/) | 获取重复属性。 |
| [get_ReminderFileParameter](./get_reminderfileparameter/) | 指定当提醒逾期时客户端应播放的声音的完整路径。 |
| [get_ReminderSet](./get_reminderset/) | 获取指示对象上是否设置了提醒的值 |
| [get_ReminderTime](./get_remindertime/) | 获取提醒的初始信号时间 |
| [get_StartDate](./get_startdate/) | 获取用户期望开始任务工作的日期。 |
| [get_State](./get_state/) | 获取 Task 对象的当前分配状态。 |
| [get_Status](./get_status/) | 获取用户在任务上的进度状态。 |
| [get_Users](./get_users/) | 获取有关任务用户的信息。 |
| [GetsFlags](./getsflags/) | 获取标志。 |
| [GetUnderlyingMessage](./getunderlyingmessage/) | 检索底层的 MapiMessage 对象。 |
| [Save (2 overloads)](./save/) | 使用指定的格式将此 MapiTask 保存到给定的流中。 |
| [set_AcceptanceState](./set_acceptancestate/) | 设置任务的接受状态。 |
| [set_ActualEffort](./set_actualeffort/) | 设置用户实际在任务上工作所花费的分钟数。 |
| [set_DateCompleted](./set_datecompleted/) | 设置用户完成任务工作的日期。 |
| [set_DueDate](./set_duedate/) | 设置用户期望完成任务工作的日期。 |
| [set_EstimatedEffort](./set_estimatedeffort/) | 设置用户期望在任务上工作的分钟数。 |
| [set_Flags](./set_flags/) | 获取 Task 对象的指示标志。 |
| [set_History](./set_history/) | 设置对 Task 对象最近一次所做更改的类型。 |
| [set_LastUpdate](./set_lastupdate/) | 设置对 Task 对象最近一次更改的日期和时间。 |
| [set_Mode](./set_mode/) | 设置 Task 对象的分配状态。 |
| [set_PercentComplete](./set_percentcomplete/) | 设置用户在任务上取得的进度。 |
| [set_Priority](./set_priority/) | 设置 Task 对象的当前优先级。 |
| [set_Recurrence](./set_recurrence/) | 设置重复属性。 |
| [set_ReminderFileParameter](./set_reminderfileparameter/) | 指定当提醒逾期时客户端应播放的声音的完整路径。 |
| [set_ReminderSet](./set_reminderset/) | 设置一个值，指示对象上是否已设置提醒 |
| [set_ReminderTime](./set_remindertime/) | 设置提醒的初始信号时间 |
| [set_StartDate](./set_startdate/) | 设置用户期望开始任务工作的日期。 |
| [set_State](./set_state/) | 设置 Task 对象的当前分配状态。 |
| [set_Status](./set_status/) | 设置用户在任务上的进度状态。 |
| [set_Users](./set_users/) | 设置有关任务用户的信息。 |
| [ToIcalendar](./toicalendar/) |  |
| [Aspose::Email::Tools::TaskConverter](./asposeemailtoolstaskconverter/) |  |

