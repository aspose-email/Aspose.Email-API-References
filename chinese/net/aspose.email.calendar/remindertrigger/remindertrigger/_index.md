---
title: "ReminderTrigger.ReminderTrigger"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ReminderTrigger 构造函数。初始化一个在绝对日期和时间触发的 ReminderTrigger 类的新实例。"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar/remindertrigger/remindertrigger/
---
## ReminderTrigger(DateTime) {#constructor_1}

初始化一个在绝对日期和时间触发的 [`ReminderTrigger`](../) 类的新实例。

```csharp
public ReminderTrigger(DateTime dateTime)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dateTime | DateTime | 触发的日期和时间。 |

### 另请参见

* class [ReminderTrigger](../)
* namespace [Aspose.Email.Calendar](../../remindertrigger/)
* assembly [Aspose.Email](../../../)

---

## ReminderTrigger(ReminderDuration, ReminderRelated) {#constructor}

初始化一个在相对于事件的时间触发的 [`ReminderTrigger`](../) 类的新实例。

```csharp
public ReminderTrigger(ReminderDuration duration, ReminderRelated related)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| duration | ReminderDuration | 相对于事件开始或结束的偏移量；负值表示在其之前的时间。 |
| related | ReminderRelated | 是否从事件的开始还是结束测量 *duration*。 |

### 另请参见

* class [ReminderDuration](../../reminderduration/)
* enum [ReminderRelated](../../reminderrelated/)
* class [ReminderTrigger](../)
* namespace [Aspose.Email.Calendar](../../remindertrigger/)
* assembly [Aspose.Email](../../../)


