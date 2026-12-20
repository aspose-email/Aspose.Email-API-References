---
title: "CalendarRecurrence.GenerateOccurrences"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод CalendarRecurrence. Генерирует каждое событие серии, начиная с её даты начала."
type: docs
weight: 110
url: /ru/net/aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/
---
## GenerateOccurrences() {#generateoccurrences}

Генерирует каждое событие серии, начиная с её даты начала.

```csharp
public DateCollection GenerateOccurrences()
```

### Возвращаемое значение

Коллекция [`DateCollection`](../../datecollection/) с датами, на которые попадает серия, в порядке возрастания.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) не задано. |

## Замечания

Серия, которая никогда не заканчивается, могла бы генерировать неограниченное количество дат, поэтому генерация останавливается в конце года 9000. Используйте `GenerateOccurrences` или `GenerateOccurrences`, чтобы запросить меньший набор.

### См. также

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(int) {#generateoccurrences_1}

Генерирует первые события серии, не более запрошенного количества.

```csharp
public DateCollection GenerateOccurrences(int nNextOccurrences)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| nNextOccurrences | Int32 | Количество событий для генерации. |

### Возвращаемое значение

Коллекция [`DateCollection`](../../datecollection/) с до *nNextOccurrences* датами, в порядке возрастания. Если серия заканчивается раньше, возвращается меньше дат.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) не задано. |
| ArgumentOutOfRangeException | *nNextOccurrences* меньше или равно нулю. |

## Замечания

Используйте эту перегрузку для серии, которая никогда не заканчивается, когда генерация каждого события невозможна.

### См. также

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime) {#generateoccurrences_2}

Генерирует события серии, попадающие в указанный диапазон дат.

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rangeStart | DateTime | Первая дата для рассмотрения. |
| rangeEnd | DateTime | Последняя дата для рассмотрения. |

### Возвращаемое значение

Коллекция [`DateCollection`](../../datecollection/) с датами внутри диапазона, в порядке возрастания.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) не задано. |

## Замечания

Используйте эту перегрузку для заполнения календарного представления, запрашивая только события периода, отображаемого на экране.

## Примеры

[C#]

```csharp
DateCollection dates = recurrence.GenerateOccurrences(
    new DateTime(2026, 11, 1), new DateTime(2026, 11, 30));
```

### См. также

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime, int) {#generateoccurrences_3}

Генерирует события серии, попадающие в указанный диапазон дат, не более запрошенного количества.

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd, 
    int nNextOccurrences)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rangeStart | DateTime | Первая дата для рассмотрения. |
| rangeEnd | DateTime | Последняя дата для рассмотрения. |
| nNextOccurrences | Int32 | Количество событий для генерации. |

### Возвращаемое значение

Коллекция [`DateCollection`](../../datecollection/) с до *nNextOccurrences* датами из диапазона, в порядке возрастания.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) не задано. |
| ArgumentOutOfRangeException | *nNextOccurrences* меньше или равно нулю. |

### См. также

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


