---
title: "类 TaskSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.TaskSaveOptions 类。任务保存选项的基类，请使用 TaskIcsSaveOptions 或 TaskMsgSaveOptions"
type: docs
weight: 920
url: /zh/net/aspose.email.calendar/tasksaveoptions/
---
## TaskSaveOptions class

任务保存选项的基类；使用 [`TaskIcsSaveOptions`](../taskicssaveoptions/) 或 [`TaskMsgSaveOptions`](../taskmsgsaveoptions/)。

```csharp
public abstract class TaskSaveOptions
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | 获取任务将被保存的格式。 |

## 备注

此抽象类仅承载 [`Task`](../task/) 保存的格式。不要直接实例化它；请改用派生类之一。

* [`TaskIcsSaveOptions`](../taskicssaveoptions/) for saving to iCalendar (ICS) format.
* [`TaskMsgSaveOptions`](../taskmsgsaveoptions/) for saving to Outlook message (MSG) format.

任意一个类的实例均可被 [`Save`](../task/save/) 和 [`Save`](../task/save/) 接受。

## 示例

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// 使用 TaskIcsSaveOptions 以获取 ICS 格式
task.Save("task.ics", new TaskIcsSaveOptions());

// 使用 TaskMsgSaveOptions 以获取 MSG 格式
task.Save("task.msg", new TaskMsgSaveOptions());
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


