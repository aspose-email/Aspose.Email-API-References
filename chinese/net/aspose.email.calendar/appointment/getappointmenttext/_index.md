---
title: "Appointment.GetAppointmentText"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 方法。返回使用指定模板格式化的约会详情。"
type: docs
weight: 350
url: /zh/net/aspose.email.calendar/appointment/getappointmenttext/
---
## GetAppointmentText(AppointmentFormattingOptions) {#getappointmenttext_1}

返回约会的详细信息，使用指定的模板进行格式化。

```csharp
public string GetAppointmentText(AppointmentFormattingOptions formattingOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| formattingOptions | AppointmentFormattingOptions | 用于格式化详情的模板。使用 [`CreateAsHtml`](../../appointmentformattingoptions/createashtml/) 获取 HTML。 |

### 返回值

约会的标题、组织者、开始和结束时间、时区、地点以及描述。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *formattingOptions* 为 `null`。 |

### 另请参见

* class [AppointmentFormattingOptions](../../appointmentformattingoptions/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)

---

## GetAppointmentText() {#getappointmenttext}

以纯文本形式返回约会的详细信息。

```csharp
public string GetAppointmentText()
```

### 返回值

约会的标题、组织者、开始和结束时间、时区、地点以及描述，使用默认的纯文本模板进行格式化。

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


