---
title: "AppointmentFormattingOptions.StartDateFormat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentFormattingOptions 属性。获取或设置开始日期和时间的模板"
type: docs
weight: 90
url: /zh/net/aspose.email.calendar/appointmentformattingoptions/startdateformat/
---
## AppointmentFormattingOptions.StartDateFormat property

获取或设置开始日期和时间的模板。

```csharp
public string StartDateFormat { get; set; }
```

### Property Value

一个复合格式字符串，其中 `{0}` 将被替换为开始日期和时间。纯文本默认值为 `StartTime: {0}`。

## 备注

开始日期模板应包含单个索引占位符 `{0}`，该占位符将被替换为约会的开始日期和时间。将其设置为 `null` 或空字符串以使用默认值。

### 另请参见

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


