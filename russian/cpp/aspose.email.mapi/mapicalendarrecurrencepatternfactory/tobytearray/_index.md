---
title: "Aspose::Email::Mapi::MapiCalendarRecurrencePatternFactory::ToByteArray метод"
linktitle: "ToByteArray"
articleTitle: "ToByteArray"
second_title: "Aspose.Email for C++"
description: "Разбирает MapiCalendarRecurrencePattern из повторения календаря."
type: docs
weight: 40
url: /ru/cpp/aspose.email.mapi/mapicalendarrecurrencepatternfactory/tobytearray/
---

## ToByteArray {#tobytearray}

Разбирает MapiCalendarRecurrencePattern из повторения календаря.

**Returns:** A parsed MapiCalendarRecurrencePattern

```cpp
ToByteArray(System::SharedPtr < MapiCalendarRecurrencePattern > recurrencePattern, System::DateTime startDate, System::DateTime endDate, System::DateTime startWhole, System::DateTime endWhole, System::DateTime clipStart, System::DateTime clipEnd, System::SharedPtr < MapiCalendarTimeZone > localTimeZone, bool isAllDay)
```

| Параметр | Описание |
| --- | --- |
| recurrencePattern | Шаблон повторения. |
| startDate | Дата начала. |
| endDate | Конечная дата. |
| startWhole | PidLidAppointmentStartWhole( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidappointmentstartwhole-canonical-property ) Для повторяющейся серии это свойство является датой и временем начала первого экземпляра в соответствии с правилом повторения. |
| endWhole | PidLidAppointmentEndWhole( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidappointmentendwhole-canonical-property ) Для повторяющейся серии свойство dispidApptEndWhole является датой и временем окончания первого экземпляра в соответствии с правилом повторения. |
| clipStart | PidLidClipStart( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidclipstart-canonical-property ) Указывает полночь даты первого экземпляра в UTC для повторяющейся серии. |
| clipEnd | PidLidClipEnd( https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/pidlidclipend-canonical-property ) Для повторяющейся серии это свойство указывает полночь даты последнего экземпляра серии в UTC, если у серии нет окончания, в этом случае значение должно быть 31 августа 4500 г., 23:59. |
| localTimeZone | Локальный часовой пояс. |
| isAllDay | Свойство AllDay. |

