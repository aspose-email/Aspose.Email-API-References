---
title: "Перечисление MapiTaskFlags"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Mapi.MapiTaskFlags. Определяет флаги задачи. Значения могут комбинироваться"
type: docs
weight: 17660
url: /ru/net/aspose.email.mapi/mapitaskflags/
---
## MapiTaskFlags enumeration

Определяет флаги задачи. Значения могут быть объединены.

```csharp
[Flags]
public enum MapiTaskFlags
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Complete | `1` | Задача завершена. |
| Accepted | `2` | Ответственный ответил на запрос задачи. |
| Updates | `4` | От ответственного требуется отправить обновление, когда задача изменяется. |
| Recurring | `8` | У задачи есть повторение. |
| StatusOnComplete | `10` | От ответственного требуется отправить отчет о статусе, когда задача завершена. |
| DeadOccurrence | `20` | Больше не будет генерироваться ни одного повторения задачи. |
| ResetReminder | `40` | Будущие повторения задачи требуют напоминаний. |

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


