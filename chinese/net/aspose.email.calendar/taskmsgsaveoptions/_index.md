---
title: "类 TaskMsgSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.TaskMsgSaveOptions 类。将任务保存为 Outlook 消息 MSG 的选项"
type: docs
weight: 910
url: /zh/net/aspose.email.calendar/taskmsgsaveoptions/
---
## TaskMsgSaveOptions class

将任务保存为 Outlook 消息（MSG）的选项。

```csharp
public sealed class TaskMsgSaveOptions : TaskSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TaskMsgSaveOptions](taskmsgsaveoptions/)() | 使用默认设置初始化 `TaskMsgSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | 获取任务将被保存的格式。 |

## 备注

在将 [`Task`](../task/) 保存为 Outlook MSG 文件时使用此类。它继承自 [`TaskSaveOptions`](../tasksaveoptions/)，并指定 MSG 格式。

此格式保留了特定于 Microsoft Outlook 的额外 MAPI 属性，因此以此方式保存的任务在 Outlook 中打开时，提醒、所有者和进度信息保持完整。

该类除了继承的 [`SaveFormat`](../tasksaveoptions/saveformat/) 外没有自己的设置；在需要 [`TaskSaveOptions`](../tasksaveoptions/) 的任何地方都传入新实例即可。

## 示例

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// 将任务保存为 MSG 文件
task.Save("task.msg", new TaskMsgSaveOptions());
```

### 另请参见

* class [TaskSaveOptions](../tasksaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


