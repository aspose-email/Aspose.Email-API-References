---
title: "ExtendedCalendar.ExtendedCalendar"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExtendedCalendar 构造函数。初始化 ExtendedCalendar 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.clients.google/extendedcalendar/extendedcalendar/
---
## ExtendedCalendar() {#constructor}

初始化 ExtendedCalendar 类的新实例。

```csharp
public ExtendedCalendar()
```

### 另请参见

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string) {#constructor_1}

初始化 ExtendedCalendar 类的新实例。

```csharp
public ExtendedCalendar(string summary)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 摘要 | 字符串 | 日历的标题。 |

### 另请参见

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string) {#constructor_2}

初始化 ExtendedCalendar 类的新实例。

```csharp
public ExtendedCalendar(string id, string summary)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 资源的标识符。 |
| 摘要 | 字符串 | 日历的标题。 |

### 另请参见

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string) {#constructor_3}

初始化 ExtendedCalendar 类的新实例。

```csharp
public ExtendedCalendar(string summary, string description, string location, string timeZone)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 摘要 | 字符串 | 日历的标题。 |
| 描述 | 字符串 | 日历的描述。 |
| location | 字符串 | 日历的地理位置（自由文本）。 |
| timeZone | 字符串 | 日历的时区。 |

### 另请参见

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string, string) {#constructor_4}

初始化 ExtendedCalendar 类的新实例。

```csharp
public ExtendedCalendar(string id, string summary, string description, string location, 
    string timeZone)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 资源的标识符。 |
| 摘要 | 字符串 | 日历的标题。 |
| 描述 | 字符串 | 日历的描述。 |
| location | 字符串 | 日历的地理位置（自由文本）。 |
| timeZone | 字符串 | 日历的时区。 |

### 另请参见

* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) {#constructor_5}

初始化 ExtendedCalendar 类的新实例。

```csharp
public ExtendedCalendar(string id, string summary, string description, string location, 
    string timeZone, string summaryOverride, string colorId, string backgroundColor, 
    string foregroundColor, bool hidden, bool selected, AccessRole accessRole, 
    KeyValuePair<ReminderMethods, int>[] defaultReminders, bool primary)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 资源的标识符。 |
| 摘要 | 字符串 | 日历的标题。 |
| 描述 | 字符串 | 日历的描述。 |
| location | 字符串 | 日历的地理位置（自由文本）。 |
| timeZone | 字符串 | 日历的时区。 |
| summaryOverride | 字符串 | 已验证用户为此日历设置的摘要。 |
| colorId | 字符串 | 日历的颜色。这是指向颜色定义中 \"calendar\" 部分条目的 ID（参见 \"colors\" 端点）。 |
| backgroundColor | 字符串 | 日历的主颜色，格式为 '#0088aa'。此属性取代基于索引的 colorId 属性。 |
| foregroundColor | 字符串 | 日历的前景颜色，格式为 '#ffffff'。此属性取代基于索引的 colorId 属性。 |
| hidden | 布尔 | 日历是否已从列表中隐藏。默认值为 False。 |
| selected | 布尔 | 日历内容是否显示在日历 UI 中。默认值为 False。 |
| accessRole | AccessRole | 已认证用户在日历上拥有的有效访问角色。只读。可能的值包括： |
| defaultReminders | KeyValuePair`2[] | 已验证用户对该日历的默认提醒。 |
| primary | 布尔 | 日历是否为已验证用户的主日历。只读。默认值为 False。 |

### 另请参见

* enum [AccessRole](../../accessrole/)
* enum [ReminderMethods](../../remindermethods/)
* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)

---

## ExtendedCalendar(string, string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) {#constructor_6}

初始化 ExtendedCalendar 类的新实例。

```csharp
public ExtendedCalendar(string id, string eTag, string summary, string description, 
    string location, string timeZone, string summaryOverride, string colorId, 
    string backgroundColor, string foregroundColor, bool hidden, bool selected, 
    AccessRole accessRole, KeyValuePair<ReminderMethods, int>[] defaultReminders, bool primary)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 资源的标识符。 |
| eTag | 字符串 | 实体标签 |
| 摘要 | 字符串 | 日历的标题。 |
| 描述 | 字符串 | 日历的描述。 |
| location | 字符串 | 日历的地理位置（自由文本）。 |
| timeZone | 字符串 | 日历的时区。 |
| summaryOverride | 字符串 | 已验证用户为此日历设置的摘要。 |
| colorId | 字符串 | 日历的颜色。这是指向颜色定义中 \"calendar\" 部分条目的 ID（参见 \"colors\" 端点）。 |
| backgroundColor | 字符串 | 日历的主颜色，格式为 '#0088aa'。此属性取代基于索引的 colorId 属性。 |
| foregroundColor | 字符串 | 日历的前景颜色，格式为 '#ffffff'。此属性取代基于索引的 colorId 属性。 |
| hidden | 布尔 | 日历是否已从列表中隐藏。默认值为 False。 |
| selected | 布尔 | 日历内容是否显示在日历 UI 中。默认值为 False。 |
| accessRole | AccessRole | 已认证用户在日历上拥有的有效访问角色。只读。可能的值包括： |
| defaultReminders | KeyValuePair`2[] | 已验证用户对该日历的默认提醒。 |
| primary | 布尔 | 日历是否为已验证用户的主日历。只读。默认值为 False。 |

### 另请参见

* enum [AccessRole](../../accessrole/)
* enum [ReminderMethods](../../remindermethods/)
* class [ExtendedCalendar](../)
* namespace [Aspose.Email.Clients.Google](../../extendedcalendar/)
* assembly [Aspose.Email](../../../)


