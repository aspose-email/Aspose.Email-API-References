---
title: "CalendarRecurrence.FromRecurrence"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод CalendarRecurrence. Создаёт повторение из XML‑шаблона повторения, используемого Microsoft Exchange Web Services."
type: docs
weight: 30
url: /ru/net/aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/
---
## FromRecurrence(string) {#fromrecurrence}

Создаёт повторение из XML‑шаблона повторения, используемого Microsoft Exchange Web Services.

```csharp
public static CalendarRecurrence FromRecurrence(string xmlString)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| xmlString | String | XML‑текст шаблона. |

### Возвращаемое значение

[`CalendarRecurrence`](../), который описывается XML.

### Исключения

| исключение | условие |
| --- | --- |
| XmlException | *xmlString* не является корректным XML. |

### См. также

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## FromRecurrence(XmlElement) {#fromrecurrence_1}

Создаёт повторение из XmlElement, содержащего XML‑шаблон повторения, используемый Microsoft Exchange Web Services.

```csharp
public static CalendarRecurrence FromRecurrence(XmlElement xmlElement)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| xmlElement | XmlElement | Элемент, содержащий шаблон. |

### Возвращаемое значение

[`CalendarRecurrence`](../), описываемый элементом.

## Замечания

Используйте эту перегрузку, когда шаблон уже является частью более крупного XML‑документа, который был разобран.

### См. также

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


