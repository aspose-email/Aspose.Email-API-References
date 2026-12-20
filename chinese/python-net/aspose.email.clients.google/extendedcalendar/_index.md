---
title: "ExtendedCalendar"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 100
url: /zh/python-net/aspose.email.clients.google/extendedcalendar/
---

## ExtendedCalendar class

针对单个日历的一组扩展元数据，例如颜色。

ExtendedCalendar 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| ExtendedCalendar() | 初始化 ExtendedCalendar 类的新实例。 |
| ExtendedCalendar(summary) | 初始化 ExtendedCalendar 类的新实例 |
| ExtendedCalendar(id, summary) | 初始化 ExtendedCalendar 类的新实例 |
| ExtendedCalendar(summary, description, location, time_zone) | 初始化 ExtendedCalendar 类的新实例 |
| ExtendedCalendar(id, summary, description, location, time_zone) | 初始化 ExtendedCalendar 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| 类型 |  |
| e_tag |  |
| id |  |
| summary | 日历的标题。 |
| description | 日历的描述。 |
| 位置 | 日历的地理位置（自由文本）。 |
| time_zone | 日历的时区。 |
| conference_properties | 获取此日历的会议属性。 |
| CALENDAR_KIND | 资源 "calendar#calendar" 的类型。 |
| summary_override | 已验证用户为此日历设置的摘要。 |
| color_id | 日历的颜色。 <br/>            这是一个 ID，指向颜色定义中 "calendar" 部分的条目（参见 "colors" 端点）。 |
| background_color | 日历的主颜色，格式为 '#0088aa'。 <br/>            此属性取代基于索引的 colorId 属性。 |
| foreground_color | 日历的前景颜色，格式为 '#ffffff'。 <br/>            此属性取代基于索引的 colorId 属性。 |
| 隐藏 | 日历是否已从列表中隐藏。 <br/>            默认值为 False。 |
| 已选择 | 日历内容是否显示在日历 UI 中。 <br/>            默认值为 False。 |
| access_role | 已认证用户在日历上拥有的有效访问角色。只读。可能的取值有： |
| 主要 | 日历是否为已认证用户的主日历。只读。 <br/>            默认值为 False。 |
| EXTENDED_CALENDAR_KIND | 资源 "calendar#calendarListEntry" 的类型。 |
| LIST_KIND | 资源列表 "calendar#calendarList" 的类型。 |

### 另请参阅

* namespace [aspose.email.clients.google](/email/python-net/aspose.email.clients.google/)
* assembly [Aspose.Email](/email/python-net/)

