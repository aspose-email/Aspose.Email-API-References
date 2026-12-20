---
title: "CalendarReader.LoadAsMultiple"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarReader 方法。读取日历中的所有事件。"
type: docs
weight: 70
url: /zh/net/aspose.email.calendar/calendarreader/loadasmultiple/
---
## CalendarReader.LoadAsMultiple method

读取日历中的所有事件。

```csharp
public List<Appointment> LoadAsMultiple()
```

### 返回值

事件，按照它们在日历中出现的顺序。

## 备注

读取始终从第一个事件开始，忽略 [`EventIndex`](../../appointmentloadoptions/eventindex/)，且 [`NextEvent`](../nextevent/) 使用的位置不会改变，因此两种读取方式可以混合使用。

## 示例

[C#]

```csharp
var reader = new CalendarReader("US-Holidays.ics");
List<Appointment> appointments = reader.LoadAsMultiple();
```

### 另请参见

* class [Appointment](../../appointment/)
* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


