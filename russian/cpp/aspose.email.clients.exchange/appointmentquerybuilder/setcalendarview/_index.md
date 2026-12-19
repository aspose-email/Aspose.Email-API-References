---
title: "Aspose::Email::Clients::Exchange::AppointmentQueryBuilder::SetCalendarView метод"
linktitle: "SetCalendarView"
articleTitle: "SetCalendarView"
second_title: "Aspose.Email for C++"
description: "Если CalendarView указан, сервис возвращает список отдельных календарных элементов и вхождений повторяющихся календарных элементов в диапазоне, указанном "
type: docs
weight: 120
url: /ru/cpp/aspose.email.clients.exchange/appointmentquerybuilder/setcalendarview/
---

## SetCalendarView {#setcalendarview}

Если указано CalendarView, сервис возвращает список отдельных календарных элементов и вхождений повторяющихся календарных элементов в диапазоне, указанном StartDate и EndDate.

**Returns:** void Aspose::Email::Clients::Exchange::

```cpp
SetCalendarView(System::DateTime startDate, System::DateTime endDate, int32_t maxEntriesReturned)
```

| Параметр | Описание |
| --- | --- |
| startDate | Определяет начало временного интервала, запрашиваемого для элементов календаря. |
| endDate | Определяет конец временного интервала, запрашиваемого для элементов календаря. |
| maxEntriesReturned | Описывает максимальное количество результатов. (Значение <= 0 означает все результаты) |

