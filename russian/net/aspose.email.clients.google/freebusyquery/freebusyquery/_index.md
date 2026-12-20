---
title: "FreebusyQuery.FreebusyQuery"
second_title: "Aspose.Email для .NET справка по API"
description: "FreebusyQuery конструктор. Инициализирует новый экземпляр класса FreebusyQuery"
type: docs
weight: 10
url: /ru/net/aspose.email.clients.google/freebusyquery/freebusyquery/
---
## FreebusyQuery() {#constructor}

Инициализирует новый экземпляр класса FreebusyQuery.

```csharp
public FreebusyQuery()
```

### См. также

* class [FreebusyQuery](../)
* namespace [Aspose.Email.Clients.Google](../../freebusyquery/)
* assembly [Aspose.Email](../../../)

---

## FreebusyQuery(DateTime, DateTime, IEnumerable&lt;string&gt;) {#constructor_1}

Инициализирует новый экземпляр класса FreebusyQuery.

```csharp
public FreebusyQuery(DateTime timeMin, DateTime timeMax, IEnumerable<string> items)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | DateTime | Конец интервала запроса. |
| timeMax | DateTime | Конец интервала запроса. |
| items | IEnumerable`1 | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### См. также

* class [FreebusyQuery](../)
* namespace [Aspose.Email.Clients.Google](../../freebusyquery/)
* assembly [Aspose.Email](../../../)

---

## FreebusyQuery(DateTime, DateTime, string, IEnumerable&lt;string&gt;) {#constructor_2}

Инициализирует новый экземпляр класса FreebusyQuery.

```csharp
public FreebusyQuery(DateTime timeMin, DateTime timeMax, string timeZone, IEnumerable<string> items)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | DateTime | Конец интервала запроса. |
| timeMax | DateTime | Конец интервала запроса. |
| timeZone | String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| items | IEnumerable`1 | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### См. также

* class [FreebusyQuery](../)
* namespace [Aspose.Email.Clients.Google](../../freebusyquery/)
* assembly [Aspose.Email](../../../)

---

## FreebusyQuery(DateTime, DateTime, string, int?, int?, IEnumerable&lt;string&gt;) {#constructor_3}

Инициализирует новый экземпляр класса FreebusyQuery.

```csharp
public FreebusyQuery(DateTime timeMin, DateTime timeMax, string timeZone, int? groupExpansionMax, 
    int? calendarExpansionMax, IEnumerable<string> items)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | DateTime | Конец интервала запроса. |
| timeMax | DateTime | Конец интервала запроса. |
| timeZone | String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| groupExpansionMax | Nullable`1 | Максимальное количество идентификаторов календарей, предоставляемых для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой больше участников, чем это значение. |
| calendarExpansionMax | Nullable`1 | Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно. |
| items | IEnumerable`1 | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### См. также

* class [FreebusyQuery](../)
* namespace [Aspose.Email.Clients.Google](../../freebusyquery/)
* assembly [Aspose.Email](../../../)

---

## FreebusyQuery(DateTime, DateTime, params string[]) {#constructor_6}

Инициализирует новый экземпляр класса FreebusyQuery.

```csharp
public FreebusyQuery(DateTime timeMin, DateTime timeMax, params string[] items)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | DateTime | Конец интервала запроса. |
| timeMax | DateTime | Конец интервала запроса. |
| items | String[] | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### См. также

* class [FreebusyQuery](../)
* namespace [Aspose.Email.Clients.Google](../../freebusyquery/)
* assembly [Aspose.Email](../../../)

---

## FreebusyQuery(DateTime, DateTime, string, params string[]) {#constructor_5}

Инициализирует новый экземпляр класса FreebusyQuery.

```csharp
public FreebusyQuery(DateTime timeMin, DateTime timeMax, string timeZone, params string[] items)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | DateTime | Конец интервала запроса. |
| timeMax | DateTime | Конец интервала запроса. |
| timeZone | String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| items | String[] | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### См. также

* class [FreebusyQuery](../)
* namespace [Aspose.Email.Clients.Google](../../freebusyquery/)
* assembly [Aspose.Email](../../../)

---

## FreebusyQuery(DateTime, DateTime, string, int?, int?, params string[]) {#constructor_4}

Инициализирует новый экземпляр класса FreebusyQuery.

```csharp
public FreebusyQuery(DateTime timeMin, DateTime timeMax, string timeZone, int? groupExpansionMax, 
    int? calendarExpansionMax, params string[] items)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeMin | DateTime | Конец интервала запроса. |
| timeMax | DateTime | Конец интервала запроса. |
| timeZone | String | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| groupExpansionMax | Nullable`1 | Максимальное количество идентификаторов календарей, предоставляемых для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой больше участников, чем это значение. |
| calendarExpansionMax | Nullable`1 | Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно. |
| items | String[] | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

### См. также

* class [FreebusyQuery](../)
* namespace [Aspose.Email.Clients.Google](../../freebusyquery/)
* assembly [Aspose.Email](../../../)


