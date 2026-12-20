---
title: "CalendarWriter.Write"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarWriter 方法。将事件写入日历"
type: docs
weight: 30
url: /zh/net/aspose.email.calendar/calendarwriter/write/
---
## CalendarWriter.Write method

将事件写入日历。

```csharp
public void Write(Appointment appointment)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 约会 | 约会 | 要写入的约会。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *appointment* 为 `null`。 |
| InvalidOperationException | 要添加事件的现有日历无效。 |

## 备注

第一次调用会写入整个日历；之后的每次调用都会将事件追加到日历中，因此可以通过单个 writer 写入任意数量的事件。

该方法将保存选项应用于 *appointment*，这会更改其 `Action`，并在选项指定时更改其时区。当操作为 `AppointmentAction.Cancel` 时，事件将作为取消写入：其状态变为 CANCELLED，摘要前缀为 "Canceled: "，并且其提醒被删除。

### 另请参见

* class [Appointment](../../appointment/)
* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)


