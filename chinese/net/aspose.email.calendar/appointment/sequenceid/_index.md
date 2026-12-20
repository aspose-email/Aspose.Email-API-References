---
title: "Appointment.SequenceId"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取事件的修订序列号，即从源读取的 iCalendar SEQUENCE 属性。"
type: docs
weight: 250
url: /zh/net/aspose.email.calendar/appointment/sequenceid/
---
## Appointment.SequenceId property

获取事件的修订序列号（iCalendar 的 SEQUENCE 属性），从源读取。

```csharp
public string SequenceId { get; }
```

### Property Value

事件的修订号，作为字符串；如果源中没有则为 `null`。

### 异常

| 异常 | 条件 |
| --- | --- |
| FormatException | 从源读取的值不是数字。 |

## 备注

该属性对调用者是只读的；写入文件或消息的数字由保存选项决定，或由接受序列号的 [`RequestApointment`](../requestapointment/) 重载决定。

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


