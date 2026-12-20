---
title: "CalendarWriter.CalendarWriter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarWriter 构造函数。初始化 CalendarWriter 类的新实例，该实例使用默认选项创建指定的文件"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar/calendarwriter/calendarwriter/
---
## CalendarWriter(string) {#constructor_2}

初始化 [`CalendarWriter`](../) 类的新实例，该实例使用默认选项创建指定的文件。

```csharp
public CalendarWriter(string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | 要创建的 ICS 文件的路径。若文件已存在，将被覆盖。 |

## 备注

默认选项会写入一个新日历，因此请使用 `CalendarWriter` 将事件追加到已存在的文件中。

### 另请参见

* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)

---

## CalendarWriter(Stream) {#constructor}

初始化一个新的 [`CalendarWriter`](../) 类实例，该实例使用默认选项写入指定的流。

```csharp
public CalendarWriter(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。它必须为空。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| InvalidOperationException | `CreateNew` 为 `true` 且 *stream* 不为空。 |

### 另请参见

* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)

---

## CalendarWriter(string, AppointmentIcsSaveOptions) {#constructor_3}

初始化一个新的 [`CalendarWriter`](../) 类实例，该实例使用指定的选项写入指定的文件。

```csharp
public CalendarWriter(string path, AppointmentIcsSaveOptions icsSaveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | ICS 文件的路径。当 `CreateNew` 为 `false` 时，文件必须已存在，事件将被添加到该文件中。 |
| icsSaveOptions | AppointmentIcsSaveOptions | 保存选项，或使用 `null` 以采用默认值。 |

### 另请参见

* class [AppointmentIcsSaveOptions](../../appointmenticssaveoptions/)
* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)

---

## CalendarWriter(Stream, AppointmentIcsSaveOptions) {#constructor_1}

初始化一个新的 [`CalendarWriter`](../) 类实例，该实例使用指定的选项写入指定的流。

```csharp
public CalendarWriter(Stream stream, AppointmentIcsSaveOptions icsSaveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。当 `CreateNew` 为 `true`（默认值）时，它必须为空。 |
| icsSaveOptions | AppointmentIcsSaveOptions | 保存选项，或使用 `null` 以采用默认值。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| InvalidOperationException | `CreateNew` 为 `true` 且 *stream* 不为空。 |

### 另请参见

* class [AppointmentIcsSaveOptions](../../appointmenticssaveoptions/)
* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)


