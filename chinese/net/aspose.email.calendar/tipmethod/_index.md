---
title: "枚举 TIPMethod"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.TIPMethod 枚举。定义与对象关联的 iTIP iCalendar 传输无关互操作协议方法"
type: docs
weight: 870
url: /zh/net/aspose.email.calendar/tipmethod/
---
## TIPMethod enumeration

定义与对象关联的 iTIP（iCalendar Transport-Independent Interoperability Protocol）方法。

```csharp
public enum TIPMethod
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 方法未设置。METHOD 属性未写入 iCalendar 对象。 |
| Publish | `1` | 发布对象以共享它，而不分配给任何人。 |
| Request | `2` | 将对象分配给一个或多个日历用户，或更新已有对象。无法处理请求的客户端可能将其视为发布。 |
| Reply | `3` | 回复请求，例如接受或拒绝。 |
| Add | `4` | 向现有对象添加一个或多个实例。 |
| Cancel | `5` | 取消现有对象的一个或多个实例。 |
| Refresh | `6` | 发送给组织者以请求对象的最新版本。 |
| Counter | `7` | 对请求提出更改建议。 |
| DeclineCounter | `8` | 由组织者发送以拒绝所提议的更改。 |

## 备注

该方法说明日历对象在日历用户之间交换时的目的，例如它是邀请用户参加会议、回复邀请，还是取消会议。它写入 iCalendar 对象的 METHOD 属性，定义见 RFC 5546 第 1.4 节。

该方法还决定接收日历应用程序如何处理该对象：例如，请求会被添加到每位与会者的日历中，而发布仅提供给订阅者。

任务的方法通过 [`Method`](../task/method/) 设置。对于约会，相同的方法集合由 [`AppointmentMethodType`](../appointmentmethodtype/) 暴露，且被 [`MethodType`](../appointment/methodtype/) 和 [`MethodType`](../appointmenticssaveoptions/methodtype/) 使用。

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


