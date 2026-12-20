---
title: "类 ExtendedCalendar"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.ExtendedCalendar 类。一组扩展元数据，例如单个日历的颜色"
type: docs
weight: 14320
url: /zh/net/aspose.email.clients.google/extendedcalendar/
---
## ExtendedCalendar class

单个日历的一组扩展元数据，例如颜色。

```csharp
public class ExtendedCalendar : Calendar
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ExtendedCalendar](extendedcalendar/#constructor)() | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar](extendedcalendar/#constructor_1)(string) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar](extendedcalendar/#constructor_2)(string, string) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar](extendedcalendar/#constructor_3)(string, string, string, string) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar](extendedcalendar/#constructor_4)(string, string, string, string, string) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar](extendedcalendar/#constructor_5)(string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar](extendedcalendar/#constructor_6)(string, string, string, string, string, string, string, string, string, string, bool, bool, AccessRole, KeyValuePair&lt;ReminderMethods, int&gt;[], bool) | 初始化 ExtendedCalendar 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AccessRole](../../aspose.email.clients.google/extendedcalendar/accessrole/) { get; } | 已认证用户在日历上拥有的有效访问角色。只读。可能的值包括： |
| virtual [BackgroundColor](../../aspose.email.clients.google/extendedcalendar/backgroundcolor/) { get; set; } | 日历的主颜色，格式为 '#0088aa'。此属性取代基于索引的 colorId 属性。 |
| virtual [ColorId](../../aspose.email.clients.google/extendedcalendar/colorid/) { get; set; } | 日历的颜色。这是指向颜色定义中 \"calendar\" 部分条目的 ID（参见 \"colors\" 端点）。 |
| virtual [ConferenceProperties](../../aspose.email.clients.google/calendar/conferenceproperties/) { get; } | 获取此日历的会议属性。 |
| virtual [DataOwner](../../aspose.email.clients.google/calendar/dataowner/) { get; set; } | 日历所有者的电子邮件。 |
| virtual [DefaultReminders](../../aspose.email.clients.google/extendedcalendar/defaultreminders/) { get; set; } | 已验证用户对该日历的默认提醒。 |
| virtual [Description](../../aspose.email.clients.google/calendar/description/) { get; set; } | 日历的描述。 |
| virtual [ETag](../../aspose.email.clients.google/basedataobject/etag/) { get; set; } | ETag（实体标签）是 HTTP 提供的用于网页缓存验证的多种机制之一，它允许客户端进行条件请求。这使缓存更高效，节省带宽，因为如果内容未改变，Web 服务器无需发送完整响应。ETag 还可用于乐观并发控制，以帮助防止对同一资源的同时更新相互覆盖。 |
| virtual [ForegroundColor](../../aspose.email.clients.google/extendedcalendar/foregroundcolor/) { get; set; } | 日历的前景颜色，格式为 '#ffffff'。此属性取代基于索引的 colorId 属性。 |
| virtual [Hidden](../../aspose.email.clients.google/extendedcalendar/hidden/) { get; set; } | 日历是否已从列表中隐藏。默认值为 False。 |
| virtual [Id](../../aspose.email.clients.google/basedataobject/id/) { get; set; } | 资源的标识符。 |
| virtual [Kind](../../aspose.email.clients.google/basedataobject/kind/) { get; } | 资源的类型 |
| virtual [Location](../../aspose.email.clients.google/calendar/location/) { get; set; } | 日历的地理位置（自由文本）。 |
| virtual [NotificationSettings](../../aspose.email.clients.google/extendedcalendar/notificationsettings/) { get; set; } | 已验证用户为此日历接收的通知。 |
| virtual [Primary](../../aspose.email.clients.google/extendedcalendar/primary/) { get; set; } | 日历是否为已验证用户的主日历。只读。默认值为 False。 |
| virtual [Selected](../../aspose.email.clients.google/extendedcalendar/selected/) { get; set; } | 日历内容是否显示在日历 UI 中。默认值为 False。 |
| virtual [Summary](../../aspose.email.clients.google/calendar/summary/) { get; set; } | 日历的标题。 |
| virtual [SummaryOverride](../../aspose.email.clients.google/extendedcalendar/summaryoverride/) { get; set; } | 已验证用户为此日历设置的摘要。 |
| virtual [TimeZone](../../aspose.email.clients.google/calendar/timezone/) { get; set; } | 日历的时区。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.clients.google/extendedcalendar/tostring/)() | 返回表示对象实例的字符串。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [ExtendedCalendarKind](../../aspose.email.clients.google/extendedcalendar/extendedcalendarkind/) | 资源 "calendar#calendarListEntry" 的类型。 |
| const [ListKind](../../aspose.email.clients.google/extendedcalendar/listkind/) | 资源列表 "calendar#calendarList" 的类型。 |

### 另请参见

* class [Calendar](../calendar/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


