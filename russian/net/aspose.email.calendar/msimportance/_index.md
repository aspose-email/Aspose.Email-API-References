---
title: "Перечисление MSImportance"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.MSImportance. Определяет важность события, как используется в Microsoft Outlook и Exchange свойством XMICROSOFTCDOIMPORTANCE"
type: docs
weight: 600
url: /ru/net/aspose.email.calendar/msimportance/
---
## MSImportance enumeration

Определяет важность события, как используется в Microsoft Outlook и Exchange (свойство X-MICROSOFT-CDO-IMPORTANCE).

```csharp
public enum MSImportance
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| NotDefined | `-1` | Важность не установлена. Свойство X-MICROSOFT-CDO-IMPORTANCE не записывается. |
| Low | `0` | Низкая важность. Outlook помечает элемент стрелкой низкого приоритета. |
| Normal | `1` | Обычная важность. Это обычное значение для события и отображается без маркера приоритета. |
| High | `2` | Высокая важность. Outlook помечает элемент восклицательным знаком высокого приоритета. |

## Замечания

Важность отображается в Outlook как маркер высокого или низкого приоритета на элементе. Это не влияет на планирование события ни в каком случае.

Это значение записывается только в форматы, поддерживающие расширения календаря Microsoft, такие как файлы ICS, создаваемые для Outlook и Exchange, и файлы MSG.

## Примеры

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftImportance = MSImportance.High;
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


