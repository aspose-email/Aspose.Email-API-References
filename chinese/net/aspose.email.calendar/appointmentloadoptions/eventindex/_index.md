---
title: "AppointmentLoadOptions.EventIndex"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentLoadOptions 属性。获取或设置在日历包含多个事件时要加载的 VEVENT 事件的零基索引。对于 CalendarReader，它是要读取的第一个事件的索引。默认值为 0。"
type: docs
weight: 40
url: /zh/net/aspose.email.calendar/appointmentloadoptions/eventindex/
---
## AppointmentLoadOptions.EventIndex property

获取或设置在日历包含多个事件时要加载的事件 (VEVENT) 的零基索引。对于 [`CalendarReader`](../../calendarreader/)，它是要读取的第一个事件的索引。默认值为 0。

```csharp
public int EventIndex { get; set; }
```

### Property Value

要加载的事件的零基索引。

## 备注

[`Load`](../../appointment/load/) returns a single appointment, so this option selects which event of a multi-event calendar it returns. To read every event of such a calendar, use [`CalendarReader`](../../calendarreader/) instead.

### 另请参见

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


