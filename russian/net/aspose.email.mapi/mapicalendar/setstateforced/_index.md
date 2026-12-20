---
title: "MapiCalendar.SetStateForced"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiCalendar. Устанавливает состояние объекта календаря, переопределяя любое поведение по умолчанию"
type: docs
weight: 280
url: /ru/net/aspose.email.mapi/mapicalendar/setstateforced/
---
## MapiCalendar.SetStateForced method

Устанавливает состояние объекта календаря, переопределяя любое поведение по умолчанию.

```csharp
public void SetStateForced(MapiCalendarState state)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| состояние | MapiCalendarState | Новое состояние, которое будет применено к объекту календаря. |

## Замечания

По умолчанию, когда создаётся встреча, её состояние — Meeting. Когда встреча получена во входящих получателя, она меняется на Received, и её класс сообщения устанавливается в "IPM.Schedule.Meeting.Request". Использование этого метода для ручной установки состояния в Received может помешать корректной отправке элемента другим получателям. Однако это позволяет информации об организаторе быть видимой в сохранённом файле MSG.

### См. также

* enum [MapiCalendarState](../../mapicalendarstate/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


