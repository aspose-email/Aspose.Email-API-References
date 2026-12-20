---
title: "AppointmentLoadOptions.DetectEncoding"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentLoadOptions 属性。获取或设置是否根据字节顺序标记（BOM）检测数据的文本编码。默认值为 false。"
type: docs
weight: 30
url: /zh/net/aspose.email.calendar/appointmentloadoptions/detectencoding/
---
## AppointmentLoadOptions.DetectEncoding property

获取或设置是否从字节顺序标记 (BOM) 检测数据的文本编码。默认值为 `false`。

```csharp
public bool DetectEncoding { get; set; }
```

### Property Value

`true` 表示从字节顺序标记获取编码；`false` 表示将数据读取为 UTF-8。

## 备注

对以非 UTF-8 的 Unicode 编码（如 UTF-16）保存的文件启用此选项，以便正确读取主题、描述或位置中的非 ASCII 字符。

### 另请参见

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


