---
title: "类 ReminderTrigger"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderTrigger 类。定义提醒在绝对日期时间或相对于事件开始或结束的时间触发的时机。"
type: docs
weight: 860
url: /zh/net/aspose.email.calendar/remindertrigger/
---
## ReminderTrigger class

定义提醒何时触发：在绝对日期和时间，或相对于事件开始或结束的时间。

```csharp
public class ReminderTrigger
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReminderTrigger](remindertrigger/#constructor_1)(DateTime) | 初始化一个在绝对日期时间触发的 `ReminderTrigger` 类的新实例。 |
| [ReminderTrigger](remindertrigger/#constructor)(ReminderDuration, ReminderRelated) | 初始化一个相对于事件时间触发的 `ReminderTrigger` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [DateTime](../../aspose.email.calendar/remindertrigger/datetime/) { get; set; } | 获取或设置触发器的绝对日期和时间。设置后会清除[`Duration`](./duration/)；`DateTime.MinValue` 表示未设置。 |
| [Duration](../../aspose.email.calendar/remindertrigger/duration/) { get; set; } | 获取或设置相对于事件开始或结束的触发时间。设置后会清除[`DateTime`](./datetime/)。 |
| [Related](../../aspose.email.calendar/remindertrigger/related/) { get; set; } | 获取或设置[`Duration`](./duration/)是从事件开始还是结束计量。该属性在使用绝对[`DateTime`](./datetime/)时不适用。 |

## 备注

此类允许您以两种方式指定提醒触发条件：

* [`DateTime`](./datetime/) - Triggers at an absolute point in time
* [`Duration`](./duration/) with [`Related`](./related/) - Triggers relative to the event's start or end time

使用带有 Start 的负时长可在事件之前触发，使用带有 End 的正时长可在事件之后触发。

## 示例

[C#]

```csharp
// 在事件开始前 15 分钟触发
var trigger1 = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, -15, 0)), ReminderRelated.Start);

// 在事件结束后 10 分钟触发
var trigger2 = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, 10, 0)), ReminderRelated.End);

// 在特定日期和时间触发
var trigger3 = new ReminderTrigger(new DateTime(2026, 10, 31, 13, 45, 0));
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


