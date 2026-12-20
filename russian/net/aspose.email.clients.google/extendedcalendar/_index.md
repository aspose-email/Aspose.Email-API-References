---
title: "Класс ExtendedCalendar"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Google.ExtendedCalendar. Набор расширенных метаданных, таких как цвета для отдельного календаря"
type: docs
weight: 14320
url: /ru/net/aspose.email.clients.google/extendedcalendar/
---
## ExtendedCalendar class

Набор расширенных метаданных, например цветов, для одного календаря.

```csharp
public class ExtendedCalendar : Calendar
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ExtendedCalendar](extendedcalendar/#constructor)() | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar](extendedcalendar/#constructor_1)(string) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar](extendedcalendar/#constructor_2)(string, string) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar](extendedcalendar/#constructor_3)(string, string, string, string) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar](extendedcalendar/#constructor_4)(string, string, string, string, string) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar](extendedcalendar/#constructor_5)(string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar](extendedcalendar/#constructor_6)(string, string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) | Инициализирует новый экземпляр класса ExtendedCalendar. |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [AccessRole](../../aspose.email.clients.google/extendedcalendar/accessrole/) { get; } | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения: |
| virtual [BackgroundColor](../../aspose.email.clients.google/extendedcalendar/backgroundcolor/) { get; set; } | Основной цвет календаря в формате '#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе. |
| virtual [ColorId](../../aspose.email.clients.google/extendedcalendar/colorid/) { get; set; } | Цвет календаря. Это идентификатор, ссылающийся на запись в разделе "calendar" определения цветов (см. конечную точку "colors"). |
| virtual [ConferenceProperties](../../aspose.email.clients.google/calendar/conferenceproperties/) { get; } | Получает свойства конференций для этого календаря. |
| virtual [DataOwner](../../aspose.email.clients.google/calendar/dataowner/) { get; set; } | Электронная почта владельца календаря. |
| virtual [DefaultReminders](../../aspose.email.clients.google/extendedcalendar/defaultreminders/) { get; set; } | Напоминания по умолчанию, которые аутентифицированный пользователь имеет для этого календаря. |
| virtual [Description](../../aspose.email.clients.google/calendar/description/) { get; set; } | Описание календаря. |
| virtual [ETag](../../aspose.email.clients.google/basedataobject/etag/) { get; set; } | ETag (entity tag) — один из нескольких механизмов, которые HTTP предоставляет для проверки веб‑кэша, и который позволяет клиенту выполнять условные запросы. Это делает кэши более эффективными и экономит пропускную способность, поскольку веб‑серверу не нужно отправлять полный ответ, если содержимое не изменилось. ETag также могут использоваться для оптимистичного контроля конкурентности, как способ помочь предотвратить перезапись друг друга при одновременных обновлениях ресурса. |
| virtual [ForegroundColor](../../aspose.email.clients.google/extendedcalendar/foregroundcolor/) { get; set; } | Цвет переднего плана календаря в формате '#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе. |
| virtual [Hidden](../../aspose.email.clients.google/extendedcalendar/hidden/) { get; set; } | Указывает, скрыт ли календарь из списка. По умолчанию — False. |
| virtual [Id](../../aspose.email.clients.google/basedataobject/id/) { get; set; } | Идентификатор ресурса. |
| virtual [Kind](../../aspose.email.clients.google/basedataobject/kind/) { get; } | Тип ресурса |
| virtual [Location](../../aspose.email.clients.google/calendar/location/) { get; set; } | Географическое расположение календаря в виде свободного текста. |
| virtual [NotificationSettings](../../aspose.email.clients.google/extendedcalendar/notificationsettings/) { get; set; } | Уведомления, которые аутентифицированный пользователь получает для этого календаря. |
| virtual [Primary](../../aspose.email.clients.google/extendedcalendar/primary/) { get; set; } | Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False. |
| virtual [Selected](../../aspose.email.clients.google/extendedcalendar/selected/) { get; set; } | Указывает, отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False. |
| virtual [Summary](../../aspose.email.clients.google/calendar/summary/) { get; set; } | Заголовок календаря. |
| virtual [SummaryOverride](../../aspose.email.clients.google/extendedcalendar/summaryoverride/) { get; set; } | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| virtual [TimeZone](../../aspose.email.clients.google/calendar/timezone/) { get; set; } | Часовой пояс календаря. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.clients.google/extendedcalendar/tostring/)() | Возвращает строку, представляющую экземпляр объекта. |

## Поля

| Имя | Описание |
| --- | --- |
| const [ExtendedCalendarKind](../../aspose.email.clients.google/extendedcalendar/extendedcalendarkind/) | Тип ресурса "calendar#calendarListEntry". |
| const [ListKind](../../aspose.email.clients.google/extendedcalendar/listkind/) | Тип списка ресурсов "calendar#calendarList". |

### См. также

* class [Calendar](../calendar/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


