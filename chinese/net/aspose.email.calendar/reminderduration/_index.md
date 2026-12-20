---
title: "类 ReminderDuration"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderDuration 类。表示提醒触发器使用的时间长度或重复间隔"
type: docs
weight: 840
url: /zh/net/aspose.email.calendar/reminderduration/
---
## ReminderDuration class

表示提醒触发器使用的时间长度或重复间隔。

```csharp
public class ReminderDuration
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReminderDuration](reminderduration/)(TimeSpan) | 初始化 `ReminderDuration` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Duration](../../aspose.email.calendar/reminderduration/duration/) { get; } | 获取时间长度。负值表示事件开始或结束之前的时间。 |

## 备注

此类封装了可以为正或负的时间持续时间。它主要与[`ReminderTrigger`](../remindertrigger/) 一起使用，以指定提醒相对于事件的触发时间。

使用负时长在事件之前触发（例如，开始前 15 分钟），使用正时长在事件之后触发（例如，结束后 10 分钟）。

## 示例

[C#]

```csharp
// 事件开始前 15 分钟
var beforeTrigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(0, -15, 0)), 
    ReminderRelated.Start);

// 事件结束后 5 分钟
var afterTrigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(0, 5, 0)), 
    ReminderRelated.End);
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


