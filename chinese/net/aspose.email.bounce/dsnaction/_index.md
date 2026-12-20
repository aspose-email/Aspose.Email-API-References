---
title: "枚举 DSNAction"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Bounce.DSNAction 枚举。指示 ReportingMTA 在尝试投递消息时执行的操作。"
type: docs
weight: 390
url: /zh/net/aspose.email.bounce/dsnaction/
---
## DSNAction enumeration

指示 Reporting-MTA 在尝试投递消息后执行的操作。

```csharp
public enum DSNAction
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 无任何操作。 |
| Delayed | `1` | 指示 Reporting MTA 迄今未能投递或转发该消息，但它将继续尝试。随着消息进一步延迟或成功投递，或如果投递尝试后来被放弃，可能会发出额外的通知消息。 |
| Delivered | `2` | 指示消息已成功投递到发送者指定的收件人地址，包括对邮件列表展开的"delivery"。这并不表示消息已被阅读。这是一个终止状态，不应再期待该收件人的进一步 DSN。 |
| Expanded | `3` | 指示消息已成功投递到发送者指定的收件人地址，并由 Reporting-MTA 转发至该目的地之外的多个额外收件人地址。动作值 "expanded" 与 Delivered 不同，因为 "expanded" 不是终止状态。可能会提供进一步的 "failed" 和/或 "delayed" 通知。 |
| Failed | `4` | 指示消息无法投递给收件人。Reporting MTA 已放弃对该收件人的任何投递尝试。不应再期待进一步的通知。 |
| Relayed | `5` | 指示消息已被中继或网关至一个不承担成功投递后生成 DSN 责任的环境。除非发送者请求对该收件人的成功投递进行通知，否则不应使用此动作值。 |

### 另请参见

* namespace [Aspose.Email.Bounce](../../aspose.email.bounce/)
* assembly [Aspose.Email](../../)


