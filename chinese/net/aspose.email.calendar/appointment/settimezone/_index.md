---
title: "Appointment.SetTimeZone"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。设置事件的开始和结束时区。"
type: docs
weight: 390
url: /zh/net/aspose.email.calendar/appointment/settimezone/
---
## Appointment.SetTimeZone method

同时设置事件的开始和结束时区。

```csharp
public void SetTimeZone(string tzName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tzName | 字符串 | IANA 时区名称，例如 `America/New_York`，或 Windows 时区标识，例如 `Eastern Standard Time`。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *tzName* 为 `null`。 |
| [AsposeException](../../../aspose.email/asposeexception/) | *tzName* 不是已识别的时区。 |

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


