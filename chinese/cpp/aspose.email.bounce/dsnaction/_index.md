---
title: "DSNAction 枚举"
linktitle: "DSNAction"
articleTitle: "DSNAction"
second_title: "Aspose.Email for C++"
description: "指示 Reporting-MTA 在尝试投递邮件时所执行的操作。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.bounce/dsnaction/
---

## DSNAction enumeration (6 values)

指示 Reporting-MTA 在尝试投递邮件时所执行的操作。

| 值 | 描述 |
| --- | --- |
| 无 | 无任何操作。 |
| 已延迟 | 指示 Reporting MTA 迄今未能投递或转发该邮件，但它将继续尝试。随着邮件进一步延迟、成功投递或投递尝试被放弃，可能会发送额外的通知消息。 |
| 已投递 | 指示邮件已成功投递到发件人指定的收件人地址，包括投递到邮件列表展开器。它不表示邮件已被阅读。这是一个终止状态，不应再期待该收件人的进一步 DSN。 |
| 已展开 | 指示邮件已成功投递到发件人指定的收件人地址，并由 Reporting-MTA 在该目的地之外转发至多个额外的收件人地址。"expanded" 的操作值不同于 Delivered，因为 "expanded" 不是终止状态。可能会提供进一步的 "failed" 和/或 "delayed" 通知。 |
| 已失败 | 指示邮件无法投递给收件人。Reporting MTA 已放弃对该收件人的所有投递尝试。不应再期待进一步的通知。 |
| 已转发 | 指示邮件已被转发或网关至一个不负责在成功投递后生成 DSN 的环境。除非发件人请求对该收件人进行成功投递通知，否则不应使用此操作值。 |

