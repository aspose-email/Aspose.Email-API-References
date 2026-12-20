---
title: "AppointmentFormattingOptions.TitleFormat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentFormattingOptions 属性。获取或设置约会标题（摘要）的模板"
type: docs
weight: 110
url: /zh/net/aspose.email.calendar/appointmentformattingoptions/titleformat/
---
## AppointmentFormattingOptions.TitleFormat property

获取或设置标题（约会摘要）的模板。

```csharp
public string TitleFormat { get; set; }
```

### Property Value

一个复合格式字符串，其中 `{0}` 将被替换为标题。纯文本默认值为 `Title: {0}`。

## 备注

标题模板应包含单个索引占位符 `{0}`，该占位符将被替换为约会的摘要。将其设置为 `null` 或空字符串以使用默认值。

### 另请参见

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


