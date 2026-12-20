---
title: "YearlyRecurrencePattern.YearlyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор YearlyRecurrencePattern. Инициализирует новый экземпляр класса YearlyRecurrencePattern без выбранного месяца и дня."
type: docs
weight: 10
url: /ru/net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/yearlyrecurrencepattern/
---
## YearlyRecurrencePattern() {#constructor}

Инициализирует новый экземпляр класса [`YearlyRecurrencePattern`](../) без выбранного месяца и дня.

```csharp
public YearlyRecurrencePattern()
```

## Замечания

Установите [`StartMonth`](../startmonth/), а затем либо [`StartOffset`](../startoffset/), либо [`StartPosition`](../startposition/) вместе с [`StartDay`](../startday/) в новом экземпляре.

### См. также

* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## YearlyRecurrencePattern(int, CalendarMonth) {#constructor_2}

Инициализирует новый экземпляр класса [`YearlyRecurrencePattern`](../), который повторяется в день, выбранный по дате.

```csharp
public YearlyRecurrencePattern(int startOffset, CalendarMonth startMonth)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startOffset | Int32 | День месяца, от 1 до 31, или от -1 до -31 для подсчёта с конца месяца. |
| startMonth | CalendarMonth | Месяц, в котором происходит событие. |

### См. также

* enum [CalendarMonth](../../calendarmonth/)
* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## YearlyRecurrencePattern(CalendarDay, CalendarMonth, DayPosition) {#constructor_1}

Инициализирует новый экземпляр класса [`YearlyRecurrencePattern`](../), который повторяется в день, выбранный по его позиции в месяце.

```csharp
public YearlyRecurrencePattern(CalendarDay startDay, CalendarMonth startMonth, 
    DayPosition startPosition)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startDay | CalendarDay | День недели или группа дней, например WeekDay. |
| startMonth | CalendarMonth | Месяц, в котором происходит событие. |
| startPosition | DayPosition | Какое вхождение дня в этом месяце, в который происходит событие. |

### См. также

* enum [CalendarDay](../../calendarday/)
* enum [CalendarMonth](../../calendarmonth/)
* enum [DayPosition](../../dayposition/)
* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


