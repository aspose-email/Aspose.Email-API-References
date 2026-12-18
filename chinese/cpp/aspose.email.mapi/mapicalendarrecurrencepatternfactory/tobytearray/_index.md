---
title: "Aspose::Email::Mapi::MapiCalendarRecurrencePatternFactory::ToByteArray 方法"
linktitle: "ToByteArray"
articleTitle: "ToByteArray"
second_title: "Aspose.Email for C++"
description: "从日历重复中解析 MapiCalendarRecurrencePattern。"
type: docs
weight: 40
url: /zh/cpp/aspose.email.mapi/mapicalendarrecurrencepatternfactory/tobytearray/
---

## ToByteArray {#tobytearray}

从日历重复中解析 MapiCalendarRecurrencePattern。

**Returns:** A parsed MapiCalendarRecurrencePattern

```cpp
ToByteArray(System::SharedPtr < MapiCalendarRecurrencePattern > recurrencePattern, System::DateTime startDate, System::DateTime endDate, System::DateTime startWhole, System::DateTime endWhole, System::DateTime clipStart, System::DateTime clipEnd, System::SharedPtr < MapiCalendarTimeZone > localTimeZone, bool isAllDay)
```

| 参数 | 描述 |
| --- | --- |
| recurrencePattern | 重复模式。 |
| startDate | 开始日期。 |
| endDate | 结束日期。 |
| startWhole | PidLidAppointmentStartWhole( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidappointmentstartwhole-canonical-property ) 对于重复系列，此属性是根据重复模式的第一个实例的开始日期和时间。 |
| endWhole | PidLidAppointmentEndWhole( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidappointmentendwhole-canonical-property ) 对于重复系列，dispidApptEndWhole 属性是根据重复模式的第一个实例的结束日期和时间。 |
| clipStart | PidLidClipStart( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidclipstart-canonical-property ) 指定重复系列中第一个实例在 UTC 的午夜时间。 |
| clipEnd | PidLidClipEnd( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidclipend-canonical-property ) 对于循环系列，此属性指定循环系列最后一次实例的日期在 UTC 的午夜，除非该循环系列没有结束，在这种情况下值必须是公元 4500 年 8 月 31 日 23:59。 |
| localTimeZone | 本地时区。 |
| isAllDay | AllDay 属性。 |

