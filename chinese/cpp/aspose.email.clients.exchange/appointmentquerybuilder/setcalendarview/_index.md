---
title: "Aspose::Email::Clients::Exchange::AppointmentQueryBuilder::SetCalendarView 方法"
linktitle: "SetCalendarView"
articleTitle: "SetCalendarView"
second_title: "Aspose.Email for C++"
description: "如果指定了 CalendarView，服务将返回单个日历项以及在指定范围内的循环日历项的出现列表 "
type: docs
weight: 120
url: /zh/cpp/aspose.email.clients.exchange/appointmentquerybuilder/setcalendarview/
---

## SetCalendarView {#setcalendarview}

如果指定了 CalendarView，服务将返回单个日历项目以及在 StartDate 和 EndDate 指定范围内的循环日历项目的发生实例列表。

**Returns:** void Aspose::Email::Clients::Exchange::

```cpp
SetCalendarView(System::DateTime startDate, System::DateTime endDate, int32_t maxEntriesReturned)
```

| 参数 | 描述 |
| --- | --- |
| startDate | 标识查询日历项的时间跨度的开始。 |
| endDate | 标识查询日历项的时间跨度的结束。 |
| maxEntriesReturned | 描述结果的最大数量。（值 <= 0 表示所有结果） |

