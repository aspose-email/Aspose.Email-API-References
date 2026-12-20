---
title: "枚举 Frequency"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.Frequency enum. 指定重复规则的频率以及其间隔计数的时间单位"
type: docs
weight: 720
url: /zh/net/aspose.email.calendar.recurrences/frequency/
---
## Frequency enumeration

指定重复规则的频率：其间隔计数的时间单位。

```csharp
public enum Frequency
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未设置频率，因此规则不会重复。 |
| Secondly | `1` | 事件基于一秒或更长的间隔重复。 |
| Minutely | `2` | 事件基于一分钟或更长的间隔重复。 |
| Hourly | `3` | 事件基于一小时或更长的间隔重复。 |
| Daily | `4` | 事件基于一天或更长的间隔重复。 |
| Weekly | `5` | 事件基于一周或更长的间隔重复。 |
| Monthly | `6` | 事件基于一个月或更长的间隔重复。 |
| Yearly | `7` | 事件基于一年或更长的间隔重复。 |

## 备注

频率和间隔共同决定事件的重复频率：Weekly 频率且间隔为二表示每隔一周重复一次。

次日频率 Secondly、Minutely 和 Hourly 由 RFC 5545 定义，但在日历应用中很少得到支持。

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


