---
title: "DSNAction"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 20
url: /zh/python-net/aspose.email.bounce/dsnaction/
---

## DSNAction enumeration

指示 Reporting-MTA 在尝试投递消息时执行的操作。

## Members
| 成员名称 | 描述 |
| :- | :- |
| 无 | 无任何操作。 |
| DELAYED | 指示报告 MTA 到目前为止无法投递或转发该消息，但它将继续尝试。随着消息进一步延迟或成功投递，或如果投递尝试随后被放弃，可能会发出额外的通知消息。 |
| DELIVERED | 指示该消息已成功投递到发送者指定的收件人地址，包括对邮件列表展开器的 "delivery"。这并不表示消息已被阅读。这是一个终止状态，不应再期待该收件人的进一步 DSN。 |
| EXPANDED | 指示该消息已成功投递到发送者指定的收件人地址，并由 Reporting-MTA 在该目的地之外转发到多个额外的收件人地址。动作值 "expanded" 与 Delivered 不同，因为 "expanded" 不是终止状态。可能会提供进一步的 "failed" 和/或 "delayed" 通知。 |
| FAILED | 指示该消息无法投递给收件人。Reporting MTA 已放弃对该收件人的所有投递尝试。不应再期待进一步的通知。 |
| RELAYED | 指示该消息已被中继或网关转发到一个不承担成功投递后生成 DSN 责任的环境中。除非发送者已请求对该收件人进行成功投递的通知，否则不应使用此动作值。 |

### 另请参阅

* namespace [aspose.email.bounce](/email/python-net/aspose.email.bounce/)
* assembly [Aspose.Email](/email/python-net/)

