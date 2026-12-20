---
title: "Appointment.Appointment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 构造函数。使用事件的地点、时间、组织者和与会者初始化 Appointment 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar/appointment/appointment/
---
## Appointment(string, DateTime, DateTime, MailAddress, MailAddressCollection) {#constructor}

使用地点、时间、组织者和与会者初始化 [`Appointment`](../) 类的新实例。

```csharp
public Appointment(string location, DateTime startDate, DateTime endDate, MailAddress organizer, 
    MailAddressCollection attendees)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| location | 字符串 | 事件的地点。 |
| startDate | DateTime | 事件的开始日期和时间。 |
| endDate | DateTime | 事件的结束日期和时间。 |
| organizer | MailAddress | 事件的组织者。 |
| 与会者 | MailAddressCollection | 事件的与会者。 |

### 另请参见

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Appointment(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection) {#constructor_1}

使用事件的位置、摘要、描述、时间、组织者和与会者初始化一个新的 [`Appointment`](../) 类实例。

```csharp
public Appointment(string location, string summary, string description, DateTime startDate, 
    DateTime endDate, MailAddress organizer, MailAddressCollection attendees)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| location | 字符串 | 事件的地点。 |
| 摘要 | 字符串 | 事件的摘要（主题）。 |
| 描述 | 字符串 | 事件的纯文本描述。 |
| startDate | DateTime | 事件的开始日期和时间。 |
| endDate | DateTime | 事件的结束日期和时间。 |
| organizer | MailAddress | 事件的组织者。 |
| 与会者 | MailAddressCollection | 事件的与会者。 |

### 另请参见

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Appointment(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, string) {#constructor_3}

使用显式唯一标识符初始化一个新的 [`Appointment`](../) 类实例。

```csharp
public Appointment(string location, string summary, string description, DateTime startDate, 
    DateTime endDate, MailAddress organizer, MailAddressCollection attendees, string uid)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| location | 字符串 | 事件的地点。 |
| 摘要 | 字符串 | 事件的摘要（主题）。 |
| 描述 | 字符串 | 事件的纯文本描述。 |
| startDate | DateTime | 事件的开始日期和时间。 |
| endDate | DateTime | 事件的结束日期和时间。 |
| organizer | MailAddress | 事件的组织者。 |
| 与会者 | MailAddressCollection | 事件的与会者。 |
| uid | 字符串 | 事件的唯一标识符（iCalendar UID 属性）。 |

### 另请参见

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Appointment(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, RecurrencePattern) {#constructor_2}

为循环事件初始化一个新的 [`Appointment`](../) 类实例。

```csharp
public Appointment(string location, string summary, string description, DateTime startDate, 
    DateTime endDate, MailAddress organizer, MailAddressCollection attendees, 
    RecurrencePattern recurrencePattern)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| location | 字符串 | 事件的地点。 |
| 摘要 | 字符串 | 事件的摘要（主题）。 |
| 描述 | 字符串 | 事件的纯文本描述。 |
| startDate | DateTime | 事件的开始日期和时间。 |
| endDate | DateTime | 事件的结束日期和时间。 |
| organizer | MailAddress | 事件的组织者。 |
| 与会者 | MailAddressCollection | 事件的与会者。 |
| recurrencePattern | RecurrencePattern | 事件的循环模式，单次出现时为 `null`。 |

### 另请参见

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [RecurrencePattern](../../../aspose.email.calendar.recurrences/recurrencepattern/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Appointment(string, string, string, DateTime, DateTime, MailAddress, MailAddressCollection, string, RecurrencePattern) {#constructor_4}

为循环事件使用显式唯一标识符初始化一个新的 [`Appointment`](../) 类实例。

```csharp
public Appointment(string location, string summary, string description, DateTime startDate, 
    DateTime endDate, MailAddress organizer, MailAddressCollection attendees, string uid, 
    RecurrencePattern recurrencePattern)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| location | 字符串 | 事件的地点。 |
| 摘要 | 字符串 | 事件的摘要（主题）。 |
| 描述 | 字符串 | 事件的纯文本描述。 |
| startDate | DateTime | 事件的开始日期和时间。 |
| endDate | DateTime | 事件的结束日期和时间。 |
| organizer | MailAddress | 事件的组织者。 |
| 与会者 | MailAddressCollection | 事件的与会者。 |
| uid | 字符串 | 事件的唯一标识符（iCalendar UID 属性）。 |
| recurrencePattern | RecurrencePattern | 事件的循环模式，单次出现时为 `null`。 |

### 另请参见

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [RecurrencePattern](../../../aspose.email.calendar.recurrences/recurrencepattern/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


