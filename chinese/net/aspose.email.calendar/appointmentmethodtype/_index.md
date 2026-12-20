---
title: "枚举 AppointmentMethodType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentMethodType 枚举。定义 iCalendar 方法（METHOD），即日历对象的 METHOD，符合 iTIP RFC 5546 的规定。"
type: docs
weight: 490
url: /zh/net/aspose.email.calendar/appointmentmethodtype/
---
## AppointmentMethodType enumeration

定义日历对象的 iCalendar METHOD，依据 iTIP（RFC 5546）规定。

```csharp
public enum AppointmentMethodType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未设置方法。日历应用程序将使用其默认行为。 |
| Publish | `1` | 发布事件以共享，但不邀请任何人。用于公共日历订阅。 |
| Request | `2` | 邀请一个或多个与会者参加事件，或更新已有邀请。用于会议请求。 |
| Reply | `3` | 回复请求，例如接受或拒绝。由与会者发送给组织者。 |
| Add | `4` | 向现有事件添加一个或多个实例。用于向循环系列中添加出现次数。 |
| Cancel | `5` | 取消现有事件的一个或多个实例。由组织者发送给与会者。 |
| Refresh | `6` | 由与会者发送给组织者，询问事件的最新版本。 |
| Counter | `7` | 由与会者发送给组织者，提议对事件进行更改。 |
| DeclineCounter | `8` | 由组织者发送给与会者，拒绝提议的更改。 |

## 备注

这些值指示与日历对象关联的目的或操作。METHOD 属性控制日历应用程序如何处理日历数据，并决定与会者可执行的操作。

使用 [`MethodType`](../appointment/methodtype/) 属性为您的约会设置方法类型。

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// 用于会议请求
appointment.MethodType = AppointmentMethodType.Request;

// 用于不带邀请的发布
appointment.MethodType = AppointmentMethodType.Publish;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


