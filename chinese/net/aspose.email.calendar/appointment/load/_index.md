---
title: "Appointment.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。从 iCalendar ICS 文件加载约会。"
type: docs
weight: 20
url: /zh/net/aspose.email.calendar/appointment/load/
---
## Load(string) {#load_3}

从 iCalendar (ICS) 文件加载约会。

```csharp
public static Appointment Load(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | ICS 文件的路径。 |

### 返回值

从文件读取的约会。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| FileNotFoundException | 由 *filePath* 指定的文件不存在。 |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | 文件不包含任何事件，或在选项设置的索引处没有事件。 |

## 备注

如果有多个事件，将加载第一个。使用 [`CalendarReader`](../../calendarreader/) 读取所有事件，或设置 `AppointmentLoadOptions.EventIndex` 以选择其他事件。

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(string, AppointmentLoadOptions) {#load_4}

使用指定的选项从 iCalendar (ICS) 文件加载约会。

```csharp
public static Appointment Load(string filePath, AppointmentLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | ICS 文件的路径。 |
| options | AppointmentLoadOptions | 控制加载的选项，例如读取文件中的哪个事件。 |

### 返回值

从文件读取的约会。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| FileNotFoundException | 由 *filePath* 指定的文件不存在。 |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | 文件不包含任何事件，或在选项设置的索引处没有事件。 |

### 另请参见

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

从 iCalendar (ICS) 数据流加载约会。

```csharp
public static Appointment Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

从流读取的约会。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | 数据不包含任何事件，或在选项设置的索引处没有事件。 |

## 备注

如果有多个事件，将加载第一个。使用 [`CalendarReader`](../../calendarreader/) 读取所有事件，或设置 `AppointmentLoadOptions.EventIndex` 以选择其他事件。

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, bool) {#load_2}

从 iCalendar (ICS) 数据流加载约会，可选择将其时间转换为本地时区。

```csharp
public static Appointment Load(Stream stream, bool applyLocalTimeZone)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| applyLocalTimeZone | 布尔 | `true` 将开始和结束时间转换为计算机的本地时区。 |

### 返回值

从流读取的约会。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | 数据不包含任何事件，或在选项设置的索引处没有事件。 |

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, AppointmentLoadOptions) {#load_1}

使用指定的选项从 iCalendar (ICS) 数据流加载约会。

```csharp
public static Appointment Load(Stream stream, AppointmentLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | AppointmentLoadOptions | 控制加载的选项，或使用 `null` 以采用默认值。 |

### 返回值

从流读取的约会。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| [AsposeInvalidOperationException](../../../aspose.email/asposeinvalidoperationexception/) | 数据不包含任何事件，或在选项设置的索引处没有事件。 |

### 另请参见

* class [AppointmentLoadOptions](../../appointmentloadoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


