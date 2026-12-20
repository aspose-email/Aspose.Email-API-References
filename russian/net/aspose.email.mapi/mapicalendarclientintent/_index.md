---
title: "Перечисление MapiCalendarClientIntent"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Mapi.MapiCalendarClientIntent. Определяет действия, выполненные пользователем на совещании. Значения могут быть объединены"
type: docs
weight: 16850
url: /ru/net/aspose.email.mapi/mapicalendarclientintent/
---
## MapiCalendarClientIntent enumeration

Определяет действия, которые пользователь предпринял в отношении встречи. Значения могут быть объединены.

```csharp
[Flags]
public enum MapiCalendarClientIntent
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Manager | `1` | Пользователь является владельцем объекта встречи. |
| Delegate | `2` | Пользователь является делегатом, действующим над объектом встречи в папке календаря делегирующего. |
| DeletedWithNoResponse | `4` | Пользователь удалил объект встречи без отправки ответа организатору. |
| DeletedExceptionWithNoResponse | `8` | Пользователь удалил исключение из повторяющейся серии без отправки ответа организатору. |
| RespondedTentative | `10` | Пользователь предварительно принял запрос на встречу. |
| RespondedAccept | `20` | Пользователь принял запрос на встречу. |
| RespondedDecline | `40` | Пользователь отклонил запрос на встречу. |
| ModifiedStartTime | `80` | Пользователь изменил время начала. |
| ModifiedEndTime | `100` | Пользователь изменил время окончания. |
| ModifiedLocation | `200` | Пользователь изменил место проведения встречи. |
| RespondedExceptionDecline | `400` | Пользователь отклонил исключение из повторяющейся серии. |
| Canceled | `800` | Пользователь отменил запрос на встречу. |
| ExceptionCanceled | `1000` | Пользователь отменил исключение из повторяющейся серии. |

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


