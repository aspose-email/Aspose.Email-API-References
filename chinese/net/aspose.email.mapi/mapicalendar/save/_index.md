---
title: "MapiCalendar.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiCalendar 方法。使用指定的选项将日历项保存到文件"
type: docs
weight: 260
url: /zh/net/aspose.email.mapi/mapicalendar/save/
---
## Save(string, MapiCalendarSaveOptions) {#save_5}

将日历项保存到具有指定选项的文件中。

```csharp
public void Save(string filePath, MapiCalendarSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |
| saveOptions | MapiCalendarSaveOptions | 这些选项还用于选择格式：[`MapiCalendarIcsSaveOptions`](../../mapicalendaricssaveoptions/) 用于 iCalendar，[`MapiCalendarMsgSaveOptions`](../../mapicalendarmsgsaveoptions/) 用于 MSG。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| NotSupportedException | *saveOptions* 的格式不受支持。 |

### 另请参见

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, MapiCalendarSaveOptions) {#save_2}

使用指定的选项将日历项保存到流中。

```csharp
public void Save(Stream stream, MapiCalendarSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveOptions | MapiCalendarSaveOptions | 这些选项还用于选择格式：[`MapiCalendarIcsSaveOptions`](../../mapicalendaricssaveoptions/) 用于 iCalendar，[`MapiCalendarMsgSaveOptions`](../../mapicalendarmsgsaveoptions/) 用于 MSG。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 或 *saveOptions* 为 `null`。 |
| NotSupportedException | *saveOptions* 的格式不受支持。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_3}

使用默认选项将日历项保存到 iCalendar（.ics）文件中。

```csharp
public void Save(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveFormat) {#save_4}

使用默认选项将日历项保存到指定格式的文件中。

```csharp
public void Save(string filePath, AppointmentSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要写入的文件路径。 |
| saveFormat | AppointmentSaveFormat | 格式：ICS 或 MSG。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| NotSupportedException | *saveFormat* 不受支持。 |

### 另请参见

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

使用默认选项将日历项保存到 iCalendar 格式的流中。

```csharp
public void Save(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveFormat) {#save_1}

使用默认选项将日历项保存到指定格式的流中。

```csharp
public void Save(Stream stream, AppointmentSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveFormat | AppointmentSaveFormat | 格式：ICS 或 MSG。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *saveFormat* 不受支持。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


