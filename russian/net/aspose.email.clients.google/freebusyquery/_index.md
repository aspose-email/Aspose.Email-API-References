---
title: "Класс FreebusyQuery"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Google.FreebusyQuery. Запрашивает информацию о занятости/свободном времени для набора календарей"
type: docs
weight: 14360
url: /ru/net/aspose.email.clients.google/freebusyquery/
---
## FreebusyQuery class

Запросить информацию о занятости/свободном времени для набора календарей.

```csharp
public class FreebusyQuery
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FreebusyQuery](freebusyquery/#constructor)() | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery](freebusyquery/#constructor_1)(DateTime, DateTime, IEnumerable&lt;string&gt;) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery](freebusyquery/#constructor_6)(DateTime, DateTime, params string[]) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery](freebusyquery/#constructor_2)(DateTime, DateTime, string, IEnumerable&lt;string&gt;) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery](freebusyquery/#constructor_5)(DateTime, DateTime, string, params string[]) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery](freebusyquery/#constructor_3)(DateTime, DateTime, string, int?, int?, IEnumerable&lt;string&gt;) | Инициализирует новый экземпляр класса FreebusyQuery. |
| [FreebusyQuery](freebusyquery/#constructor_4)(DateTime, DateTime, string, int?, int?, params string[]) | Инициализирует новый экземпляр класса FreebusyQuery. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CalendarExpansionMax](../../aspose.email.clients.google/freebusyquery/calendarexpansionmax/) { get; set; } | Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно. |
| [GroupExpansionMax](../../aspose.email.clients.google/freebusyquery/groupexpansionmax/) { get; set; } | Максимальное количество идентификаторов календарей, предоставляемых для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой больше участников, чем это значение. |
| [Items](../../aspose.email.clients.google/freebusyquery/items/) { get; } | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |
| [TimeMax](../../aspose.email.clients.google/freebusyquery/timemax/) { get; set; } | Конец интервала запроса. |
| [TimeMin](../../aspose.email.clients.google/freebusyquery/timemin/) { get; set; } | Начало интервала запроса. |
| [TimeZone](../../aspose.email.clients.google/freebusyquery/timezone/) { get; set; } | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |

### См. также

* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


