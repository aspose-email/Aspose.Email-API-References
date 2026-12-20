---
title: "MapiCalendar.SaveAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiCalendar 方法。异步地使用指定的保存选项将日历保存到文件。"
type: docs
weight: 270
url: /zh/net/aspose.email.mapi/mapicalendar/saveasync/
---
## SaveAsync(string, MapiCalendarSaveOptions, CancellationToken) {#saveasync_4}

异步地使用指定的保存选项将日历保存到文件中。

```csharp
public Task SaveAsync(string filePath, MapiCalendarSaveOptions saveOptions, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 文件路径 |
| saveOptions | MapiCalendarSaveOptions | 保存选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |
| NotSupportedException | 不支持指定的保存选项 |

### 另请参见

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, MapiCalendarSaveOptions, CancellationToken) {#saveasync_1}

异步地使用指定的保存选项将日历保存到流中。

```csharp
public Task SaveAsync(Stream stream, MapiCalendarSaveOptions saveOptions, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于保存的流 |
| saveOptions | MapiCalendarSaveOptions | 保存选项 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *saveOptions* 或 *stream* 为 `null` |
| NotSupportedException | 不支持指定的保存选项 |
| NotSupportedException | 流不支持写入 |

### 另请参见

* class [MapiCalendarSaveOptions](../../mapicalendarsaveoptions/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, CancellationToken) {#saveasync_5}

异步地使用默认保存选项将日历对象以 iCalendar 格式保存到文件中。

```csharp
public Task SaveAsync(string filePath, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 文件路径 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |

### 另请参见

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, AppointmentSaveFormat, CancellationToken) {#saveasync_3}

异步地使用默认保存选项将日历对象以指定格式保存到文件中。

```csharp
public Task SaveAsync(string filePath, AppointmentSaveFormat saveFormat, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 文件路径 |
| saveFormat | AppointmentSaveFormat | 保存格式 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或 `empty` |
| NotSupportedException | 不支持指定的 *saveFormat* |

### 另请参见

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_2}

异步地使用默认保存选项将日历对象以 iCalendar 格式保存到文件中。

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于保存的流 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null` |
| NotSupportedException | 流不支持写入 |

### 另请参见

* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, AppointmentSaveFormat, CancellationToken) {#saveasync}

异步地使用默认保存选项将日历对象以指定格式保存到流中。

```csharp
public Task SaveAsync(Stream stream, AppointmentSaveFormat saveFormat, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于保存的流 |
| saveFormat | AppointmentSaveFormat | 保存格式 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null` |
| NotSupportedException | 不支持指定的 *saveFormat* |
| NotSupportedException | 流不支持写入 |

### 另请参见

* enum [AppointmentSaveFormat](../../../aspose.email.calendar/appointmentsaveformat/)
* class [MapiCalendar](../)
* namespace [Aspose.Email.Mapi](../../mapicalendar/)
* assembly [Aspose.Email](../../../)


