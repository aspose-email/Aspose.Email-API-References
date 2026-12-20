---
title: "类 AppointmentFormattingOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentFormattingOptions 类。GetAppointmentText 使用的模板，用于将约会详情呈现为纯文本或 HTML"
type: docs
weight: 460
url: /zh/net/aspose.email.calendar/appointmentformattingoptions/
---
## AppointmentFormattingOptions class

[`GetAppointmentText`](../appointment/getappointmenttext/) 使用的模板，用于将约会详情呈现为纯文本或 HTML。

```csharp
public class AppointmentFormattingOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AppointmentFormattingOptions](appointmentformattingoptions/)() | 使用纯文本模板初始化 `AppointmentFormattingOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CssStyles](../../aspose.email.calendar/appointmentformattingoptions/cssstyles/) { get; set; } | 获取或设置要添加到 HTML 输出头部的标记，通常是 `<style>` 元素。 |
| [DescriptionFormat](../../aspose.email.calendar/appointmentformattingoptions/descriptionformat/) { get; set; } | 获取或设置描述的模板。 |
| [EndDateFormat](../../aspose.email.calendar/appointmentformattingoptions/enddateformat/) { get; set; } | 获取或设置结束日期和时间的模板。 |
| [IsTextFormat](../../aspose.email.calendar/appointmentformattingoptions/istextformat/) { get; } | 获取一个值，指示模板是生成纯文本还是 HTML。 |
| [LocationFormat](../../aspose.email.calendar/appointmentformattingoptions/locationformat/) { get; set; } | 获取或设置位置的模板。 |
| [OrganizerFormat](../../aspose.email.calendar/appointmentformattingoptions/organizerformat/) { get; set; } | 获取或设置组织者的模板。 |
| [StartDateFormat](../../aspose.email.calendar/appointmentformattingoptions/startdateformat/) { get; set; } | 获取或设置开始日期和时间的模板。 |
| [TimezoneFormat](../../aspose.email.calendar/appointmentformattingoptions/timezoneformat/) { get; set; } | 获取或设置时区的模板。 |
| [TitleFormat](../../aspose.email.calendar/appointmentformattingoptions/titleformat/) { get; set; } | 获取或设置标题（约会摘要）的模板。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateAsHtml](../../aspose.email.calendar/appointmentformattingoptions/createashtml/)() | 使用 HTML 模板创建格式化选项。 |

## 备注

此类提供了一种灵活的方式来自定义约会信息在转换为文本或 HTML 时的格式。每个模板都是复合格式字符串，可自定义以包含特定字段和格式。

模板使用类似 `{0}` 的索引占位符，这些占位符会被实际值（如位置、摘要或日期）替换。默认模板已针对各自格式的可读性进行优化。

使用 [`CreateAsHtml`](./createashtml/) 创建具有 HTML 格式的实例，或使用默认构造函数创建纯文本格式的实例。

## 示例

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// 使用 HTML 格式
var htmlOptions = AppointmentFormattingOptions.CreateAsHtml();
string htmlText = appointment.GetAppointmentText(htmlOptions);

// 自定义模板
var textOptions = new AppointmentFormattingOptions();
textOptions.TitleFormat = "=== {0} ===";
textOptions.LocationFormat = "Where: {0}";
string text = appointment.GetAppointmentText(textOptions);
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


