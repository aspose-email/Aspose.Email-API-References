---
title: "AppointmentLoadOptions.ApplyLocalTZ"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentLoadOptions 属性。获取或设置是否将事件的开始和结束时间转换为计算机的本地时区。默认值为 false。"
type: docs
weight: 20
url: /zh/net/aspose.email.calendar/appointmentloadoptions/applylocaltz/
---
## AppointmentLoadOptions.ApplyLocalTZ property

获取或设置是否将事件的开始和结束时间转换为计算机的本地时区。默认值为 `false`。

```csharp
public bool ApplyLocalTZ { get; set; }
```

### Property Value

`true` 表示将时间转换为本地时区；`false` 表示保持文件中存储的原始时间。

## 备注

当此选项为 `false` 时，时间按文件中记录的方式返回，对大多数日历而言即为 UTC。启用此选项可在当前机器的时区中显示事件。

### 另请参见

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


