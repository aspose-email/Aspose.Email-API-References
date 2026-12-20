---
title: "类 TaskIcsSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.TaskIcsSaveOptions 类。用于以 iCalendar ICS 格式保存任务的选项"
type: docs
weight: 900
url: /zh/net/aspose.email.calendar/taskicssaveoptions/
---
## TaskIcsSaveOptions class

将任务保存为 iCalendar（ICS）格式的选项。

```csharp
public sealed class TaskIcsSaveOptions : TaskSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TaskIcsSaveOptions](taskicssaveoptions/)() | 使用默认设置初始化 `TaskIcsSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | 获取任务将被保存的格式。 |

## 备注

在将 [`Task`](../task/) 保存到 iCalendar 文件时使用此类。它继承自 [`TaskSaveOptions`](../tasksaveoptions/) 并指定了 ICS 格式。

ICS 格式将任务存储为 VTODO 组件，因此诸如主题、开始和截止日期、状态以及完成百分比等属性会以任何 iCalendar 兼容应用程序都能读取的形式保留下来。

该类除了继承的 [`SaveFormat`](../tasksaveoptions/saveformat/) 外没有自己的设置；在需要 [`TaskSaveOptions`](../tasksaveoptions/) 的任何地方都传入新实例即可。

## 示例

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// 将任务保存为 ICS 文件
task.Save("task.ics", new TaskIcsSaveOptions());
```

### 另请参见

* class [TaskSaveOptions](../tasksaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


