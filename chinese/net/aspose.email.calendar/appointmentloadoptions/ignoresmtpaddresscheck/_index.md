---
title: "AppointmentLoadOptions.IgnoreSmtpAddressCheck"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentLoadOptions 属性。获取或设置是否跳过对与会者电子邮件地址的验证。当为 false 时，非有效 SMTP 地址的与会者会导致异常。默认值为 true。"
type: docs
weight: 50
url: /zh/net/aspose.email.calendar/appointmentloadoptions/ignoresmtpaddresscheck/
---
## AppointmentLoadOptions.IgnoreSmtpAddressCheck property

获取或设置是否跳过对与会者电子邮件地址的验证。当 `false` 时，非有效 SMTP 地址的与会者地址会导致异常。默认值为 `true`。

```csharp
public bool IgnoreSmtpAddressCheck { get; set; }
```

### Property Value

`true` 表示接受文件中存储的任何与会者地址；`false` 表示拒绝非有效 SMTP 地址。

## 备注

在加载其他应用程序生成的文件时保持默认值，因为它们可能使用非 SMTP 地址，例如 Exchange 的可分辨名称或带参数的 MAILTO URI。

### 另请参见

* class [AppointmentLoadOptions](../)
* namespace [Aspose.Email.Calendar](../../appointmentloadoptions/)
* assembly [Aspose.Email](../../../)


