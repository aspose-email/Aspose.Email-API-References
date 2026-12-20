---
title: "类 CalendarWriter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.CalendarWriter 类。将事件逐个写入 iCalendar ICS 文件或流中"
type: docs
weight: 580
url: /zh/net/aspose.email.calendar/calendarwriter/
---
## CalendarWriter class

将事件逐个写入 iCalendar（ICS）文件或流。

```csharp
public class CalendarWriter : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [CalendarWriter](calendarwriter/#constructor)(Stream) | 使用默认选项初始化 `CalendarWriter` 类的新实例，该实例写入指定的流。 |
| [CalendarWriter](calendarwriter/#constructor_2)(string) | 使用默认选项初始化 `CalendarWriter` 类的新实例，该实例创建指定的文件。 |
| [CalendarWriter](calendarwriter/#constructor_1)(Stream, AppointmentIcsSaveOptions) | 使用指定的选项初始化 `CalendarWriter` 类的新实例，该实例写入指定的流。 |
| [CalendarWriter](calendarwriter/#constructor_3)(string, AppointmentIcsSaveOptions) | 使用指定的选项初始化 `CalendarWriter` 类的新实例，该实例写入指定的文件。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email.calendar/calendarwriter/dispose/)() | 关闭底层流，包括传递给构造函数的流。 |
| [Write](../../aspose.email.calendar/calendarwriter/write/)(Appointment) | 将事件写入日历。 |

## 备注

使用此类构建包含多个事件的日历，而 [`Save`](../appointment/save/) 无法实现，因为它每次都会写入完整的日历。

默认情况下，写入器会启动一个新日历。将[`CreateNew`](../appointmenticssaveoptions/createnew/) 设置为 `false` 时，它会将事件添加到已有日历的末尾，从而可以向之前写入的日历追加事件。

完成后请释放写入器；这也会关闭流，包括传递给构造函数的流。

## 示例

此示例演示如何生成并写入多个约会到 ICS 文件中。

[C#]

```csharp
using (var writer = new CalendarWriter("MultipleEvents.ics"))
{
    // 生成并写入 10 个约会到 ICS 文件
    for (var i = 0; i < 10; i++)
    {
        var app = new Appointment(string.Empty, 
            DateTime.Now, 
            DateTime.Now, 
            "sender@domain.com", 
            "receiver@domain.com")
        {
            Description = "Appointment Example " + i,
            Summary = "Appointment: " + i
        };
        
        // 将约会写入 ICS 文件
        writer.Write(app);
    }
}
```

[Visual Basic]

```csharp
Using writer As New CalendarWriter("MultipleEvents.ics")
    ' Generate and write 10 appointments to the ICS file
    For i As Integer = 0 To 9
        Dim app As New Appointment(String.Empty, DateTime.Now, DateTime.Now, "sender@domain.com", "receiver@domain.com") With {
            .Description = "Appointment Example " & i,
            .Summary = "Appointment: " & i
        }
        
        ' Write the appointment to the ICS file
        writer.Write(app)
    Next
End Using
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


