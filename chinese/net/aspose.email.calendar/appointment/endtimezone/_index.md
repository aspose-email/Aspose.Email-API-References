---
title: "Appointment.EndTimeZone"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取或设置事件结束时的时区"
type: docs
weight: 100
url: /zh/net/aspose.email.calendar/appointment/endtimezone/
---
## Appointment.EndTimeZone property

获取或设置事件结束时的时区。

```csharp
public string EndTimeZone { get; set; }
```

### Property Value

时区标识符，以 [`EndDate`](../enddate/) 表示，若事件不包含时区则为 `null`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *value* 为 `null`。 |
| [AsposeException](../../../aspose.email/asposeexception/) | *value* 不是已识别的时区。 |

## 备注

接受 IANA 时区名称，例如 `America/New_York`，或 Windows 时区 ID，例如 `Eastern Standard Time`。无论使用哪种形式，标识符都会被标准化，因此读取回来的值可能与设置时的值不同。

使用 [`SetTimeZone`](../settimezone/) 一次性设置开始和结束时区，或使用 [`ResetTimeZone`](../resettimezone/) 将两者都设为计算机的时区。

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


