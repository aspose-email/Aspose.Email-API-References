---
title: "Appointment.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。将预约保存为 iCalendar ICS 文件。"
type: docs
weight: 380
url: /zh/net/aspose.email.calendar/appointment/save/
---
## Save(string) {#save_3}

将预约保存为 iCalendar (ICS) 文件。

```csharp
public void Save(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveFormat) {#save_4}

以指定格式（使用默认选项）将预约保存到文件中。

```csharp
public void Save(string filePath, AppointmentSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |
| saveFormat | AppointmentSaveFormat | 保存时使用的格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| NotSupportedException | *saveFormat* 不是受支持的格式。 |

### 另请参见

* enum [AppointmentSaveFormat](../../appointmentsaveformat/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(string, AppointmentSaveOptions) {#save_5}

使用指定选项将预约保存到文件中。

```csharp
public void Save(string filePath, AppointmentSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |
| saveOptions | AppointmentSaveOptions | 保存选项。它们的类型，[`AppointmentIcsSaveOptions`](../../appointmenticssaveoptions/) 或 [`AppointmentMsgSaveOptions`](../../appointmentmsgsaveoptions/)，决定格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| ArgumentNullException | *saveOptions* 为 `null`。 |
| NotSupportedException | 不支持 *saveOptions* 的类型。 |

### 另请参见

* class [AppointmentSaveOptions](../../appointmentsaveoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

以 iCalendar (ICS) 格式将预约保存到流中。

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

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveFormat) {#save_1}

以指定格式（使用默认选项）将预约保存到流中。

```csharp
public void Save(Stream stream, AppointmentSaveFormat saveFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveFormat | AppointmentSaveFormat | 保存时使用的格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *saveFormat* 不是受支持的格式。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* enum [AppointmentSaveFormat](../../appointmentsaveformat/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, AppointmentSaveOptions) {#save_2}

使用指定选项将预约保存到流中。

```csharp
public void Save(Stream stream, AppointmentSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveOptions | AppointmentSaveOptions | 保存选项。它们的类型，[`AppointmentIcsSaveOptions`](../../appointmenticssaveoptions/) 或 [`AppointmentMsgSaveOptions`](../../appointmentmsgsaveoptions/)，决定格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 或 *saveOptions* 为 `null`。 |
| NotSupportedException | 不支持 *saveOptions* 的类型。 |
| NotSupportedException | *stream* 不支持写入。 |

### 另请参见

* class [AppointmentSaveOptions](../../appointmentsaveoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


