---
title: "类 CalendarInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.CalendarInfo 类。表示日历信息"
type: docs
weight: 14540
url: /zh/net/aspose.email.clients.graph/calendarinfo/
---
## CalendarInfo class

表示日历信息。

```csharp
public class CalendarInfo : BaseRestObject
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [CanEdit](../../aspose.email.clients.graph/calendarinfo/canedit/) { get; set; } | 如果用户可以写入日历，则为 true；否则为 false。 |
| [CanShare](../../aspose.email.clients.graph/calendarinfo/canshare/) { get; set; } | 如果用户有权限共享日历，则为 true；否则为 false。只有创建日历的用户才能共享它。 |
| [CanViewPrivateItems](../../aspose.email.clients.graph/calendarinfo/canviewprivateitems/) { get; set; } | 如果用户可以读取已标记为私密的日历项目，则为 true；否则为 false。 |
| [Color](../../aspose.email.clients.graph/calendarinfo/color/) { get; set; } | 指定用于在 UI 中将此日历与其他日历区分开的颜色主题。属性值包括：auto、lightBlue、lightGreen、lightOrange、lightGray、lightYellow、lightTeal、lightPink、lightBrown、lightRed、maxColor。 |
| [DefaultOnlineMeetingProvider](../../aspose.email.clients.graph/calendarinfo/defaultonlinemeetingprovider/) { get; set; } | 此日历发送的会议的默认在线会议提供程序。可能的值有：unknown、skypeForBusiness、skypeForConsumer、teamsForBusiness。 |
| [IsDefaultCalendar](../../aspose.email.clients.graph/calendarinfo/isdefaultcalendar/) { get; set; } | 如果这是默认创建新事件的日历，则为 true；否则为 false。 |
| [IsRemovable](../../aspose.email.clients.graph/calendarinfo/isremovable/) { get; set; } | 指示此用户日历是否可以从用户邮箱中删除。 |
| [IsTallyingResponses](../../aspose.email.clients.graph/calendarinfo/istallyingresponses/) { get; set; } | 指示此用户日历是否支持会议响应的跟踪。仅来自用户主日历的会议邀请支持会议响应的跟踪。 |
| virtual [ItemId](../../aspose.email.clients.graph/calendarinfo/itemid/) { get; } | 获取条目 ID 的字符串表示。 |
| virtual [Name](../../aspose.email.clients.graph/calendarinfo/name/) { get; set; } | 获取或设置日历的名称。 |
| [Owner](../../aspose.email.clients.graph/calendarinfo/owner/) { get; set; } | 如果设置，则表示创建或添加该日历的用户。对于用户创建或添加的日历，owner 属性设置为该用户。对于与用户共享的日历，owner 属性设置为与用户共享该日历的人员。 |
| virtual [Properties](../../aspose.email.clients.graph/baserestobject/properties/) { get; } | 获取 mapi 属性。 |

### 另请参见

* class [BaseRestObject](../baserestobject/)
* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


