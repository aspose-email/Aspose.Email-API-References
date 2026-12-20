---
title: "枚举 ReminderRelated"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderRelated 枚举。定义相对提醒触发是从事件的开始还是结束进行测量"
type: docs
weight: 850
url: /zh/net/aspose.email.calendar/reminderrelated/
---
## ReminderRelated enumeration

定义相对提醒触发是从事件开始还是结束计量。

```csharp
public enum ReminderRelated
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Start | `0` | 触发相对于事件的开始。使用负时长可在事件之前触发。 |
| End | `1` | 触发相对于事件的结束。使用正时长可在事件之后触发。 |

## 备注

使用此枚举与 [`ReminderTrigger`](../remindertrigger/) 一起指定提醒是相对于事件的开始还是结束触发。

例如，要在会议开始前 15 分钟触发提醒，请使用 Start 并设置负时长。要在会议结束后 10 分钟触发，请使用 End 并设置正时长。

## 示例

[C#]

```csharp
// 在会议开始前 15 分钟触发
var trigger = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, -15, 0)), ReminderRelated.Start);

// 在会议结束后 10 分钟触发
var trigger = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, 10, 0)), ReminderRelated.End);
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


