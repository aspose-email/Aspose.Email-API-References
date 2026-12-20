---
title: "MonthlyRecurrencePattern.MonthlyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор MonthlyRecurrencePattern. Инициализирует новый экземпляр класса MonthlyRecurrencePattern без выбранного дня."
type: docs
weight: 10
url: /ru/net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/monthlyrecurrencepattern/
---
## MonthlyRecurrencePattern() {#constructor}

Инициализирует новый экземпляр класса [`MonthlyRecurrencePattern`](../) без выбранного дня.

```csharp
public MonthlyRecurrencePattern()
```

## Замечания

Установите либо [`StartOffset`](../startoffset/), либо [`StartPosition`](../startposition/) вместе с [`StartDay`](../startday/) в новом экземпляре, чтобы указать, в какой день месяца происходит событие.

### См. также

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## MonthlyRecurrencePattern(int, int) {#constructor_2}

Инициализирует новый экземпляр класса [`MonthlyRecurrencePattern`](../), который повторяется в день, выбранный по дате.

```csharp
public MonthlyRecurrencePattern(int startOffset, int interval)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startOffset | Int32 | День месяца, от 1 до 31, или от -1 до -31 для подсчёта с конца месяца. |
| интервал | Int32 | Количество месяцев между двумя вхождениями. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *interval* отрицателен. |

### См. также

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## MonthlyRecurrencePattern(DayPosition, CalendarDay, int) {#constructor_1}

Инициализирует новый экземпляр класса [`MonthlyRecurrencePattern`](../), который повторяется в день, выбранный по его позиции в месяце.

```csharp
public MonthlyRecurrencePattern(DayPosition startPosition, CalendarDay startDay, int interval)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startPosition | DayPosition | Какое вхождение дня в месяце соответствует событию. |
| startDay | CalendarDay | День недели или группа дней, например WeekDay. |
| интервал | Int32 | Количество месяцев между двумя вхождениями. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *interval* отрицателен. |

### См. также

* enum [DayPosition](../../dayposition/)
* enum [CalendarDay](../../calendarday/)
* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


