---
title: "AppointmentReminder.Repeat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentReminder 属性。获取或设置提醒首次触发后再次重复的次数。请与 Duration 一起使用"
type: docs
weight: 80
url: /zh/net/aspose.email.calendar/appointmentreminder/repeat/
---
## AppointmentReminder.Repeat property

获取或设置提醒首次触发后再次重复的次数。请与 `Duration` 一起使用。

```csharp
public int Repeat { get; set; }
```

### Property Value

提醒再次触发的次数；默认值为 0。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 分配的值为负数。 |

## 示例

此示例将提醒再重复三次，间隔五分钟。

[C#]

```csharp
reminder.Repeat = 3;
reminder.Duration = new ReminderDuration(new TimeSpan(0, 5, 0));
```

### 另请参见

* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


