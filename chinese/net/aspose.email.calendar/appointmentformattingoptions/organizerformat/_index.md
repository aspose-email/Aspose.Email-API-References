---
title: "AppointmentFormattingOptions.OrganizerFormat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentFormattingOptions 属性。获取或设置组织者的模板"
type: docs
weight: 80
url: /zh/net/aspose.email.calendar/appointmentformattingoptions/organizerformat/
---
## AppointmentFormattingOptions.OrganizerFormat property

获取或设置组织者的模板。

```csharp
public string OrganizerFormat { get; set; }
```

### Property Value

一个复合格式字符串，其中 `{0}` 将被组织者替换。纯文本默认值为 `Organizer: {0}`。

## 备注

组织者模板应包含一个索引占位符 `{0}`，该占位符将被组织者的电子邮件地址替换。将其设置为 `null` 或空字符串以使用默认值。

### 另请参见

* class [AppointmentFormattingOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentformattingoptions/)
* assembly [Aspose.Email](../../../)


