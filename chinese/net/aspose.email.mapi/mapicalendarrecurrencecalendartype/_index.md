---
title: "枚举 MapiCalendarRecurrenceCalendarType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarRecurrenceCalendarType 枚举。定义计算重复的日历系统"
type: docs
weight: 16960
url: /zh/net/aspose.email.mapi/mapicalendarrecurrencecalendartype/
---
## MapiCalendarRecurrenceCalendarType enumeration

定义循环计算所使用的日历系统。

```csharp
public enum MapiCalendarRecurrenceCalendarType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Default | `0` | 公历；如果模式类型为 `HjMonth`、`HjMonthNth` 或 `HjMonthEnd`，则为 Hijri（伊斯兰）日历。 |
| CAL_GREGORIAN | `1` | 本地化的公历。 |
| CAL_GREGORIAN_US | `2` | 美国公历。 |
| CAL_JAPAN | `3` | 日本天皇纪元历。 |
| CAL_TAIWAN | `4` | 台湾历。 |
| CAL_KOREA | `5` | 韩国檀君纪元历。 |
| CAL_HIJRI | `6` | Hijri（阿拉伯阴历）历。 |
| CAL_THAI | `7` | 泰国历。 |
| CAL_HEBREW | `8` | 希伯来阴历。 |
| CAL_GREGORIAN_ME_FRENCH | `9` | 中东法式公历。 |
| CAL_GREGORIAN_ARABIC | `10` | 阿拉伯公历。 |
| CAL_GREGORIAN_XLIT_ENGLISH | `11` | 格里高利转写的英文日历。 |
| CAL_GREGORIAN_XLIT_FRENCH | `12` | 格里高利转写的法文日历。 |
| CAL_LUNAR_JAPANESE | `14` | 日本阴历。 |
| CAL_CHINESE_LUNAR | `15` | 中国阴历。 |
| CAL_SAKA | `16` | 萨卡纪元日历。 |
| CAL_LUNAR_ETO_CHN | `17` | 中国阴历 ETO 日历。 |
| CAL_LUNAR_ETO_KOR | `18` | 韩国阴历 ETO 日历。 |
| CAL_LUNAR_ROKUYOU | `19` | 六曜阴历。 |
| CAL_LUNAR_KOREAN | `20` | 韩国阴历。 |
| CAL_UMALQURA | `23` | 乌姆·阿尔·库拉日历。 |

## 备注

`Default` 表示格里高利日历，除非是 [`MapiCalendarRecurrencePatternType`](../mapicalendarrecurrencepatterntype/) 的 Hijri 模式类型，这些使用 Hijri 日历。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


