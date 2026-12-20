---
title: "枚举 CalendarRoleType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.CalendarRoleType 枚举。表示日历的共享或委派权限级别"
type: docs
weight: 14560
url: /zh/net/aspose.email.clients.graph/calendarroletype/
---
## CalendarRoleType enumeration

表示日历的共享或委派权限级别。

```csharp
public enum CalendarRoleType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 日历未与用户共享。 |
| FreeBusyRead | `1` | 用户是可以查看日历上所有者空闲/忙碌状态的接收者。 |
| LimitedRead | `2` | 用户是可以查看日历上空闲/忙碌状态以及事件标题和地点的接收者。 |
| Read | `3` | 用户是可以查看日历上所有事件详细信息（除所有者的私人事件外）的接收者。 |
| Write | `4` | 用户是可以查看所有详细信息（除私人事件外）并编辑日历上事件的接收者。 |
| DelegateWithoutPrivateEventAccess | `5` | 用户是拥有写入权限但无法查看日历上所有者私人事件信息的委托人。 |
| DelegateWithPrivateEventAccess | `6` | 用户是拥有写入权限并且可以查看日历上所有者私人事件信息的委托人。 |
| Custom | `7` | 用户对日历拥有自定义权限。 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


