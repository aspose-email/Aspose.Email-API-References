---
title: "Aspose::Email::Clients::Google::ExtendedCalendar::ExtendedCalendar конструктор"
linktitle: "ExtendedCalendar"
articleTitle: "ExtendedCalendar"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса ExtendedCalendar."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.google/extendedcalendar/extendedcalendar/
---

## ExtendedCalendar (1 of 7) {#extendedcalendar_1}

Инициализирует новый экземпляр класса ExtendedCalendar.

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar()
```

---

## ExtendedCalendar (2 of 7) {#extendedcalendar_2}

Инициализирует новый экземпляр класса ExtendedCalendar.

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String summary)
```

| Параметр | Описание |
| --- | --- |
| краткое описание | Название календаря. |

---

## ExtendedCalendar (3 of 7) {#extendedcalendar_3}

Инициализирует новый экземпляр класса ExtendedCalendar.

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String summary)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор ресурса. |
| краткое описание | Название календаря. |

---

## ExtendedCalendar (4 of 7) {#extendedcalendar_4}

Инициализирует новый экземпляр класса ExtendedCalendar.

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String summary, System::String description, System::String location, System::String timeZone)
```

| Параметр | Описание |
| --- | --- |
| краткое описание | Название календаря. |
| описание | Описание календаря. |
| местоположение | Географическое расположение календаря в виде свободного текста. |
| timeZone | Часовой пояс календаря. |

---

## ExtendedCalendar (5 of 7) {#extendedcalendar_5}

Инициализирует новый экземпляр класса ExtendedCalendar.

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String summary, System::String description, System::String location, System::String timeZone)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор ресурса. |
| краткое описание | Название календаря. |
| описание | Описание календаря. |
| местоположение | Географическое расположение календаря в виде свободного текста. |
| timeZone | Часовой пояс календаря. |

---

## ExtendedCalendar (6 of 7) {#extendedcalendar_6}

Инициализирует новый экземпляр класса ExtendedCalendar.

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String summary, System::String description, System::String location, System::String timeZone, System::String summaryOverride, System::String colorId, System::String backgroundColor, System::String foregroundColor, bool hidden, bool selected, Aspose::Email::Clients::Google::AccessRole accessRole, System::ArrayPtr< System::Collections::Generic::KeyValuePair< ReminderMethods , int32_t >> defaultReminders, bool primary)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор ресурса. |
| краткое описание | Название календаря. |
| описание | Описание календаря. |
| местоположение | Географическое расположение календаря в виде свободного текста. |
| timeZone | Часовой пояс календаря. |
| summaryOverride | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| colorId | Цвет календаря. Это идентификатор, ссылающийся на запись в разделе "calendar" определения цветов (см. конечную точку "colors"). |
| backgroundColor | Основной цвет календаря в формате '#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе. |
| foregroundColor | Цвет переднего плана календаря в формате '#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе. |
| скрытый | Указывает, скрыт ли календарь из списка. По умолчанию — False. |
| выбранный | Указывает, отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False. |
| роль доступа | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения: |
| напоминания по умолчанию | Напоминания по умолчанию, которые аутентифицированный пользователь имеет для этого календаря. |
| основной | Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False. |

---

## ExtendedCalendar (7 of 7) {#extendedcalendar_7}

Инициализирует новый экземпляр класса ExtendedCalendar.

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String eTag, System::String summary, System::String description, System::String location, System::String timeZone, System::String summaryOverride, System::String colorId, System::String backgroundColor, System::String foregroundColor, bool hidden, bool selected, Aspose::Email::Clients::Google::AccessRole accessRole, System::ArrayPtr< System::Collections::Generic::KeyValuePair< ReminderMethods , int32_t >> defaultReminders, bool primary)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор ресурса. |
| eTag | Тег сущности |
| краткое описание | Название календаря. |
| описание | Описание календаря. |
| местоположение | Географическое расположение календаря в виде свободного текста. |
| timeZone | Часовой пояс календаря. |
| summaryOverride | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| colorId | Цвет календаря. Это идентификатор, ссылающийся на запись в разделе "calendar" определения цветов (см. конечную точку "colors"). |
| backgroundColor | Основной цвет календаря в формате '#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе. |
| foregroundColor | Цвет переднего плана календаря в формате '#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе. |
| скрытый | Указывает, скрыт ли календарь из списка. По умолчанию — False. |
| выбранный | Указывает, отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False. |
| роль доступа | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения: |
| напоминания по умолчанию | Напоминания по умолчанию, которые аутентифицированный пользователь имеет для этого календаря. |
| основной | Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False. |

