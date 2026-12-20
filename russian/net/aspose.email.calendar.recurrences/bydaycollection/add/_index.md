---
title: "ByDayCollection.Add"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ByDayCollection. Добавляет ByDay в коллекцию."
type: docs
weight: 10
url: /ru/net/aspose.email.calendar.recurrences/bydaycollection/add/
---
## Add(ByDay) {#add}

Добавляет [`ByDay`](../../byday/) в коллекцию.

```csharp
public int Add(ByDay byDay)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| byDay | ByDay | Элемент, который нужно добавить в коллекцию. |

### Возвращаемое значение

Нулевой индекс только что добавленного элемента.

## Замечания

Эта перегрузка скрывает Add, чтобы вернуть индекс нового элемента.

### См. также

* class [ByDay](../../byday/)
* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)

---

## Add(DayOfWeek) {#add_2}

Создаёт [`ByDay`](../../byday/), представляющий все вхождения указанного дня недели, и добавляет его в коллекцию.

```csharp
public int Add(DayOfWeek dayOfWeek)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| dayOfWeek | DayOfWeek | День недели. |

### Возвращаемое значение

Нулевой индекс только что добавленного элемента.

## Примеры

[C#]

```csharp
// Каждый понедельник и каждый четверг периода
rule.ByDay.Add(DayOfWeek.Monday);
rule.ByDay.Add(DayOfWeek.Thursday);
```

### См. также

* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)

---

## Add(int, DayOfWeek) {#add_1}

Создаёт [`ByDay`](../../byday/) для указанного вхождения дня недели и добавляет его в коллекцию.

```csharp
public int Add(int nthOccurrence, DayOfWeek dayOfWeek)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| nthOccurrence | Int32 | Повторение дня недели, от -53 до 53; 0 означает все повторения. |
| dayOfWeek | DayOfWeek | День недели. |

### Возвращаемое значение

Нулевой индекс только что добавленного элемента.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | *nthOccurrence* меньше -53 или больше 53. |

### См. также

* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)


