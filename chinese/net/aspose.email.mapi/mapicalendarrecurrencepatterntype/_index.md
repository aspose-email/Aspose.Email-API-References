---
title: "枚举 MapiCalendarRecurrencePatternType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarRecurrencePatternType 枚举。定义重复模式的类型"
type: docs
weight: 17010
url: /zh/net/aspose.email.mapi/mapicalendarrecurrencepatterntype/
---
## MapiCalendarRecurrencePatternType enumeration

定义循环模式的类型。

```csharp
public enum MapiCalendarRecurrencePatternType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Day | `0` | 该事件具有每日重复。 |
| Week | `1` | 该事件具有每周重复。 |
| Month | `2` | 该事件具有月度重复。 |
| MonthEnd | `4` | 该事件发生在每月的最后一天。 |
| MonthNth | `3` | 该事件发生在每月的第 N 个工作日。 |
| HjMonth | `10` | 该事件在伊斯兰历中具有月度重复。 |
| HjMonthNth | `11` | 该事件在伊斯兰历中发生在每月的第 N 个工作日。 |
| HjMonthEnd | `12` | 该事件在伊斯兰历中发生在每月的最后一天。 |

## 备注

此枚举定义了 MAPI 日历项支持的各种重复模式类型，包括每日、每周、每月和每年模式。某些模式同时支持公历和伊斯兰历系统（例如，HjMonth 用于伊斯兰月度重复）。模式类型决定在相应的 [`MapiCalendarRecurrencePattern`](../mapicalendarrecurrencepattern/) 实现中哪些属性是有意义的。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


