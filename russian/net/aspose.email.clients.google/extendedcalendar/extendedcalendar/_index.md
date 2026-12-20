---
title: "ExtendedCalendar.ExtendedCalendar"
second_title: "Aspose.Email для .NET справка по API"
description: "ExtendedCalendar конструктор. Инициализирует новый экземпляр класса ExtendedCalendar."
type: docs
weight: 10
url: /ru/net/aspose.email.clients.google/extendedcalendar/extendedcalendar/
---
## ExtendedCalendar() {#constructor}

Инициализирует новый экземпляр класса ExtendedCalendar.

```csharp
public ExtendedCalendar()
```

### См. также

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string) {#constructor_1}

Инициализирует новый экземпляр класса ExtendedCalendar.

```csharp
public ExtendedCalendar(string summary)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| summary | String | Заголовок календаря. |

### См. также

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string) {#constructor_2}

Инициализирует новый экземпляр класса ExtendedCalendar.

```csharp
public ExtendedCalendar(string id, string summary)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор ресурса. |
| summary | String | Заголовок календаря. |

### См. также

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string) {#constructor_3}

Инициализирует новый экземпляр класса ExtendedCalendar.

```csharp
public ExtendedCalendar(string summary, string description, string location, string timeZone)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| summary | String | Заголовок календаря. |
| description | String | Описание календаря. |
| location | String | Географическое расположение календаря в виде свободного текста. |
| timeZone | String | Часовой пояс календаря. |

### См. также

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string, string) {#constructor_4}

Инициализирует новый экземпляр класса ExtendedCalendar.

```csharp
public ExtendedCalendar(string id, string summary, string description, string location, 
    string timeZone)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор ресурса. |
| summary | String | Заголовок календаря. |
| description | String | Описание календаря. |
| location | String | Географическое расположение календаря в виде свободного текста. |
| timeZone | String | Часовой пояс календаря. |

### См. также

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) {#constructor_5}

Инициализирует новый экземпляр класса ExtendedCalendar.

```csharp
public ExtendedCalendar(string id, string summary, string description, string location, 
    string timeZone, string summaryOverride, string colorId, string backgroundColor, 
    string foregroundColor, bool hidden, bool selected, AccessRole accessRole, 
    KeyValuePair<ReminderMethods, int>[] defaultReminders, bool primary)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор ресурса. |
| summary | String | Заголовок календаря. |
| description | String | Описание календаря. |
| location | String | Географическое расположение календаря в виде свободного текста. |
| timeZone | String | Часовой пояс календаря. |
| summaryOverride | String | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| colorId | String | Цвет календаря. Это идентификатор, ссылающийся на запись в разделе "calendar" определения цветов (см. конечную точку "colors"). |
| backgroundColor | String | Основной цвет календаря в формате '#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе. |
| foregroundColor | String | Цвет переднего плана календаря в формате '#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе. |
| hidden | Boolean | Указывает, скрыт ли календарь из списка. По умолчанию — False. |
| selected | Boolean | Указывает, отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False. |
| accessRole | AccessRole | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения: |
| defaultReminders | KeyValuePair`2[] | Напоминания по умолчанию, которые аутентифицированный пользователь имеет для этого календаря. |
| primary | Boolean | Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False. |

### См. также

* enum [AccessRole](../../accessrole/)
* enum [ReminderMethods](../../remindermethods/)
* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) {#constructor_6}

Инициализирует новый экземпляр класса ExtendedCalendar.

```csharp
public ExtendedCalendar(string id, string eTag, string summary, string description, 
    string location, string timeZone, string summaryOverride, string colorId, 
    string backgroundColor, string foregroundColor, bool hidden, bool selected, 
    AccessRole accessRole, KeyValuePair<ReminderMethods, int>[] defaultReminders, bool primary)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | String | Идентификатор ресурса. |
| eTag | String | Тег сущности |
| summary | String | Заголовок календаря. |
| description | String | Описание календаря. |
| location | String | Географическое расположение календаря в виде свободного текста. |
| timeZone | String | Часовой пояс календаря. |
| summaryOverride | String | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| colorId | String | Цвет календаря. Это идентификатор, ссылающийся на запись в разделе "calendar" определения цветов (см. конечную точку "colors"). |
| backgroundColor | String | Основной цвет календаря в формате '#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе. |
| foregroundColor | String | Цвет переднего плана календаря в формате '#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе. |
| hidden | Boolean | Указывает, скрыт ли календарь из списка. По умолчанию — False. |
| selected | Boolean | Указывает, отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False. |
| accessRole | AccessRole | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения: |
| defaultReminders | KeyValuePair`2[] | Напоминания по умолчанию, которые аутентифицированный пользователь имеет для этого календаря. |
| primary | Boolean | Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False. |

### См. также

* enum [AccessRole](../../accessrole/)
* enum [ReminderMethods](../../remindermethods/)
* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)


