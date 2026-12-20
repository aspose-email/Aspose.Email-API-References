---
title: "ByNumberCollection.Add"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ByNumberCollection. Добавляет месяц, неделю, день, час, минуту или секунду в коллекцию"
type: docs
weight: 10
url: /ru/net/aspose.email.calendar.recurrences/bynumbercollection/add/
---
## Add(int) {#add}

Добавляет месяц, неделю, день, час, минуту или секунду в коллекцию.

```csharp
public int Add(int value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | Int32 | Значение для добавления. |

### Возвращаемое значение

Нулевой индекс только что добавленного элемента.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | *value* находится за пределами допустимого диапазона для единицы времени этой коллекции. |

## Замечания

Допустимый диапазон зависит от единицы времени коллекции. Если единица позволяет, отрицательное значение отсчитывается от конца периода, поэтому -1 соответствует последнему дню, месяцу или неделе.

### См. также

* class [ByNumberCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bynumbercollection/)
* assembly [Aspose.Email](../../../)

---

## Add(int[]) {#add_2}

Добавляет несколько месяцев, недель, дней, часов, минут или секунд в коллекцию одновременно.

```csharp
public void Add(int[] values)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| values | Int32[] | Значения для добавления. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *values* равно `null`. |
| ArgumentOutOfRangeException | Одно из значений находится за пределами допустимого диапазона для единицы времени этой коллекции. |

## Замечания

Значения добавляются последовательно, поэтому те, что предшествуют ошибочному значению, сохраняются при неудачном вызове.

### См. также

* class [ByNumberCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bynumbercollection/)
* assembly [Aspose.Email](../../../)


