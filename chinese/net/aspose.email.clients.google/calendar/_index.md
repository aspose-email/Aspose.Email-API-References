---
title: "类 Calendar"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.Calendar 类。一组元数据，例如单个日历的描述"
type: docs
weight: 14250
url: /zh/net/aspose.email.clients.google/calendar/
---
## Calendar class

单个日历的一组元数据，例如描述。

```csharp
public class Calendar : BaseDataObject
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Calendar](calendar/#constructor)() | 初始化 Calendar 类的新实例。 |
| [Calendar](calendar/#constructor_1)(string) | 初始化 Calendar 类的新实例。 |
| [Calendar](calendar/#constructor_2)(string, string) | 初始化 Calendar 类的新实例。 |
| [Calendar](calendar/#constructor_3)(string, string, string, string) | 初始化 Calendar 类的新实例。 |
| [Calendar](calendar/#constructor_4)(string, string, string, string, string) | 初始化 Calendar 类的新实例。 |
| [Calendar](calendar/#constructor_5)(string, string, string, string, string, string) | 初始化 Calendar 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [ConferenceProperties](../../aspose.email.clients.google/calendar/conferenceproperties/) { get; } | 获取此日历的会议属性。 |
| virtual [DataOwner](../../aspose.email.clients.google/calendar/dataowner/) { get; set; } | 日历所有者的电子邮件。 |
| virtual [Description](../../aspose.email.clients.google/calendar/description/) { get; set; } | 日历的描述。 |
| virtual [ETag](../../aspose.email.clients.google/basedataobject/etag/) { get; set; } | ETag（实体标签）是 HTTP 提供的用于网页缓存验证的多种机制之一，它允许客户端进行条件请求。这使缓存更高效，节省带宽，因为如果内容未改变，Web 服务器无需发送完整响应。ETag 还可用于乐观并发控制，以帮助防止对同一资源的同时更新相互覆盖。 |
| virtual [Id](../../aspose.email.clients.google/basedataobject/id/) { get; set; } | 资源的标识符。 |
| virtual [Kind](../../aspose.email.clients.google/basedataobject/kind/) { get; } | 资源的类型 |
| virtual [Location](../../aspose.email.clients.google/calendar/location/) { get; set; } | 日历的地理位置（自由文本）。 |
| virtual [Summary](../../aspose.email.clients.google/calendar/summary/) { get; set; } | 日历的标题。 |
| virtual [TimeZone](../../aspose.email.clients.google/calendar/timezone/) { get; set; } | 日历的时区。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.clients.google/calendar/tostring/)() | 返回表示对象实例的字符串。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [CalendarKind](../../aspose.email.clients.google/calendar/calendarkind/) | 资源的类型 "calendar#calendar"。 |

### 另请参见

* class [BaseDataObject](../basedataobject/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


