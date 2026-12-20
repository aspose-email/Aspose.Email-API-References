---
title: "AppointmentIcsSaveOptions.CreateNew"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentIcsSaveOptions 属性。获取或设置是否创建新日历（true 为默认），或将事件添加到现有日历的末尾（false）。"
type: docs
weight: 40
url: /zh/net/aspose.email.calendar/appointmenticssaveoptions/createnew/
---
## AppointmentIcsSaveOptions.CreateNew property

获取或设置是创建新日历（`true`，默认）还是将事件添加到现有日历的末尾（`false`）。

```csharp
public bool CreateNew { get; set; }
```

### Property Value

`true` 表示写入完整日历以替换目标的内容；`false` 表示将事件追加到已有的日历中。

## 示例

此示例将两个事件写入单个 ICS 文件。

[C#]

```csharp
first.Save("calendar.ics", new AppointmentIcsSaveOptions { CreateNew = true });
second.Save("calendar.ics", new AppointmentIcsSaveOptions { CreateNew = false });
```

### 另请参见

* class [AppointmentIcsSaveOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmenticssaveoptions/)
* assembly [Aspose.Email](../../../)


