---
title: "CalendarReader.NextEvent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarReader 方法。读取下一个事件并将其放入 Current 中可用。"
type: docs
weight: 80
url: /zh/net/aspose.email.calendar/calendarreader/nextevent/
---
## CalendarReader.NextEvent method

读取下一个事件并在 `Current` 中提供。

```csharp
public bool NextEvent()
```

### 返回值

如果已读取事件并且可以从 [`Current`](../current/) 获取，则为 `true`；如果没有更多事件，则为 `false`。

## 备注

第一次调用读取位于 [`EventIndex`](../../appointmentloadoptions/eventindex/) 的事件，这使得可以跳过日历开头的事件。

### 另请参见

* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


