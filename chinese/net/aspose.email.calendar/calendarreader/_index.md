---
title: "类 CalendarReader"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.CalendarReader 类。逐个读取 iCalendar ICS 文件或流中的事件"
type: docs
weight: 570
url: /zh/net/aspose.email.calendar/calendarreader/
---
## CalendarReader class

逐个读取 iCalendar（ICS）文件或流中的事件。

```csharp
public class CalendarReader
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [CalendarReader](calendarreader/#constructor)(Stream) | 初始化 `CalendarReader` 类的新实例，以默认选项读取指定的流。 |
| [CalendarReader](calendarreader/#constructor_2)(string) | 初始化 `CalendarReader` 类的新实例，以默认选项读取指定的文件。 |
| [CalendarReader](calendarreader/#constructor_1)(Stream, AppointmentLoadOptions) | 初始化 `CalendarReader` 类的新实例，以指定的选项读取指定的流。 |
| [CalendarReader](calendarreader/#constructor_3)(string, AppointmentLoadOptions) | 初始化 `CalendarReader` 类的新实例，以指定的选项读取指定的文件。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Count](../../aspose.email.calendar/calendarreader/count/) { get; } | 获取日历中事件（VEVENT 组件）的数量。 |
| [Current](../../aspose.email.calendar/calendarreader/current/) { get; } | 获取上一次调用 `NextEvent` 读取的事件，首次调用前为 `null`。 |
| [IsMultiEvents](../../aspose.email.calendar/calendarreader/ismultievents/) { get; } | 获取一个值，指示日历是否包含多个事件。 |
| [Method](../../aspose.email.calendar/calendarreader/method/) { get; } | 获取日历的 iCalendar METHOD。 |
| [Version](../../aspose.email.calendar/calendarreader/version/) { get; } | 获取日历的版本：iCalendar 为 2.0，vCalendar 为 1.0。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [LoadAsMultiple](../../aspose.email.calendar/calendarreader/loadasmultiple/)() | 读取日历中的所有事件。 |
| [NextEvent](../../aspose.email.calendar/calendarreader/nextevent/)() | 读取下一个事件并在 `Current` 中提供。 |

## 备注

对于包含多个事件的日历，请使用此类，因为 [`Load`](../appointment/load/) 只会返回单个约会。

在创建读取器时会解析日历。调用 [`NextEvent`](./nextevent/) 直至返回 `false`，并从 [`Current`](./current/) 获取每个事件，或调用 [`LoadAsMultiple`](./loadasmultiple/) 一次性获取所有事件。仅读取事件（VEVENT 组件）；任务和空闲/忙碌组件将被忽略。

读取器不保持对源的打开句柄：文件在构造函数内读取并关闭，因此之后无需释放任何资源。

## 示例

此示例演示如何从 ICS 文件读取多个事件并将其存储在 [`Appointment`](../appointment/) 对象列表中。

[C#]

```csharp
// 创建一个列表来保存约会
var appointments = new List<Appointment>();

// 使用 ICS 文件路径初始化 CalendarReader
var reader = new CalendarReader("US-Holidays.ics");

// 遍历 ICS 文件中的事件
while (reader.NextEvent())
{
    // 将当前事件添加到约会列表中
    appointments.Add(reader.Current);
}

// 正在处理约会……
```

[Visual Basic]

```csharp
' Create a list to hold the appointments
Dim appointments As New List(Of Appointment)

' Initialize CalendarReader with the ICS file path
Dim reader As New CalendarReader("US-Holidays.ics")

' Iterate through the events in the ICS file
While reader.NextEvent()
    ' Add the current event to the appointments list
    appointments.Add(reader.Current)
End While

' Working with the appointments...
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


