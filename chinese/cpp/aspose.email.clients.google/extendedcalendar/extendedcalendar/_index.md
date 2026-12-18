---
title: "Aspose::Email::Clients::Google::ExtendedCalendar::ExtendedCalendar 构造函数"
linktitle: "ExtendedCalendar"
articleTitle: "ExtendedCalendar"
second_title: "Aspose.Email for C++"
description: "初始化 ExtendedCalendar 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.google/extendedcalendar/extendedcalendar/
---

## ExtendedCalendar (1 of 7) {#extendedcalendar_1}

初始化 ExtendedCalendar 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar()
```

---

## ExtendedCalendar (2 of 7) {#extendedcalendar_2}

初始化 ExtendedCalendar 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String summary)
```

| 参数 | 描述 |
| --- | --- |
| 摘要 | 日历的标题。 |

---

## ExtendedCalendar (3 of 7) {#extendedcalendar_3}

初始化 ExtendedCalendar 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String summary)
```

| 参数 | 描述 |
| --- | --- |
| id | 资源的标识符。 |
| 摘要 | 日历的标题。 |

---

## ExtendedCalendar (4 of 7) {#extendedcalendar_4}

初始化 ExtendedCalendar 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String summary, System::String description, System::String location, System::String timeZone)
```

| 参数 | 描述 |
| --- | --- |
| 摘要 | 日历的标题。 |
| 描述 | 日历的描述。 |
| 位置 | 日历的地理位置（自由文本）。 |
| timeZone | 日历的时区。 |

---

## ExtendedCalendar (5 of 7) {#extendedcalendar_5}

初始化 ExtendedCalendar 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String summary, System::String description, System::String location, System::String timeZone)
```

| 参数 | 描述 |
| --- | --- |
| id | 资源的标识符。 |
| 摘要 | 日历的标题。 |
| 描述 | 日历的描述。 |
| 位置 | 日历的地理位置（自由文本）。 |
| timeZone | 日历的时区。 |

---

## ExtendedCalendar (6 of 7) {#extendedcalendar_6}

初始化 ExtendedCalendar 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String summary, System::String description, System::String location, System::String timeZone, System::String summaryOverride, System::String colorId, System::String backgroundColor, System::String foregroundColor, bool hidden, bool selected, Aspose::Email::Clients::Google::AccessRole accessRole, System::ArrayPtr< System::Collections::Generic::KeyValuePair< ReminderMethods , int32_t >> defaultReminders, bool primary)
```

| 参数 | 描述 |
| --- | --- |
| id | 资源的标识符。 |
| 摘要 | 日历的标题。 |
| 描述 | 日历的描述。 |
| 位置 | 日历的地理位置（自由文本）。 |
| timeZone | 日历的时区。 |
| summaryOverride | 已认证用户为该日历设置的摘要。 |
| colorId | 日历的颜色。这是指向颜色定义中 "calendar" 部分条目的 ID（参见 "colors" 端点）。 |
| backgroundColor | 日历的主颜色，格式为 '#0088aa'。此属性覆盖基于索引的 colorId 属性。 |
| foregroundColor | 日历的前景颜色，格式为 '#ffffff'。此属性覆盖基于索引的 colorId 属性。 |
| 隐藏 | 日历是否已从列表中隐藏。默认值为 False。 |
| 已选 | 日历内容是否在日历 UI 中显示。默认值为 False。 |
| 访问角色 | 已认证用户在日历上拥有的有效访问角色。只读。可能的取值有： |
| 默认提醒 | 已认证用户对该日历的默认提醒。 |
| 主要 | 日历是否为已认证用户的主日历。只读。默认值为 False。 |

---

## ExtendedCalendar (7 of 7) {#extendedcalendar_7}

初始化 ExtendedCalendar 类的新实例。

**Returns:** Aspose::Email::Clients::Google::

```cpp
ExtendedCalendar(System::String id, System::String eTag, System::String summary, System::String description, System::String location, System::String timeZone, System::String summaryOverride, System::String colorId, System::String backgroundColor, System::String foregroundColor, bool hidden, bool selected, Aspose::Email::Clients::Google::AccessRole accessRole, System::ArrayPtr< System::Collections::Generic::KeyValuePair< ReminderMethods , int32_t >> defaultReminders, bool primary)
```

| 参数 | 描述 |
| --- | --- |
| id | 资源的标识符。 |
| eTag | 实体标签 |
| 摘要 | 日历的标题。 |
| 描述 | 日历的描述。 |
| 位置 | 日历的地理位置（自由文本）。 |
| timeZone | 日历的时区。 |
| summaryOverride | 已认证用户为该日历设置的摘要。 |
| colorId | 日历的颜色。这是指向颜色定义中 "calendar" 部分条目的 ID（参见 "colors" 端点）。 |
| backgroundColor | 日历的主颜色，格式为 '#0088aa'。此属性覆盖基于索引的 colorId 属性。 |
| foregroundColor | 日历的前景颜色，格式为 '#ffffff'。此属性覆盖基于索引的 colorId 属性。 |
| 隐藏 | 日历是否已从列表中隐藏。默认值为 False。 |
| 已选 | 日历内容是否在日历 UI 中显示。默认值为 False。 |
| 访问角色 | 已认证用户在日历上拥有的有效访问角色。只读。可能的取值有： |
| 默认提醒 | 已认证用户对该日历的默认提醒。 |
| 主要 | 日历是否为已认证用户的主日历。只读。默认值为 False。 |

