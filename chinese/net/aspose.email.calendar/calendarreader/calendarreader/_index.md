---
title: "CalendarReader.CalendarReader"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarReader 构造函数。初始化一个新的 CalendarReader 类实例，该实例使用默认选项读取指定的文件。"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar/calendarreader/calendarreader/
---
## CalendarReader(string) {#constructor_2}

初始化一个新的 [`CalendarReader`](../) 类实例，该实例使用默认选项读取指定的文件。

```csharp
public CalendarReader(string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | ICS 文件的路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| FileNotFoundException | 由 *path* 指定的文件不存在。 |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` 超出了最后一个事件。 |

### 另请参见

* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)

---

## CalendarReader(string, AppointmentLoadOptions) {#constructor_3}

初始化一个新的 [`CalendarReader`](../) 类实例，该实例使用指定的选项读取指定的文件。

```csharp
public CalendarReader(string path, AppointmentLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | ICS 文件的路径。 |
| options | AppointmentLoadOptions | 控制加载的选项，或使用 `null` 以采用默认值。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| FileNotFoundException | 由 *path* 指定的文件不存在。 |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` 超出了最后一个事件。 |

### 另请参见

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)

---

## CalendarReader(Stream) {#constructor}

初始化一个新的 [`CalendarReader`](../) 类实例，该实例使用默认选项读取指定的流。

```csharp
public CalendarReader(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | iCalendar 数据流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` 超出了最后一个事件。 |

### 另请参见

* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)

---

## CalendarReader(Stream, AppointmentLoadOptions) {#constructor_1}

初始化一个新的 [`CalendarReader`](../) 类实例，该实例使用指定的选项读取指定的流。

```csharp
public CalendarReader(Stream stream, AppointmentLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | iCalendar 数据流。 |
| options | AppointmentLoadOptions | 控制加载的选项，或使用 `null` 以采用默认值。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| InvalidOperationException | `AppointmentLoadOptions.EventIndex` 超出了最后一个事件。 |

### 另请参见

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [CalendarReader](../)
* namespace [Aspose.Email.Calendar](../../calendarreader/)
* assembly [Aspose.Email](../../../)


