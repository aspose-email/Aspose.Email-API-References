---
title: "FileCompatibilityMode 枚举"
linktitle: "FileCompatibilityMode"
articleTitle: "FileCompatibilityMode"
second_title: "Aspose.Email for C++"
description: "定义在加载或保存消息时必须进行的内部转换。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/filecompatibilitymode/
---

## FileCompatibilityMode enumeration (3 values)

定义在加载或保存消息时必须进行的内部转换。默认情况下，CR 不会被替换为 CRLF，Tnef 附件也不会被保存。

| 值 | 描述 |
| --- | --- |
| 无 | 未设置任何值。 |
| AllowCROnly | 显示强制将换行符替换为 CRLF 的必要性。 |
| PreserveTnefAttachments | 控制 TNEF 附件的保存行为。此选项影响在加载时已解码的 winmail.dat TNEF 附件（如果存在）的消息。如果设置了此选项，先前已解码并提取的 TNEF 将在保存消息时再次编码并打包回 winmail.dat 附件中。默认情况下未设置此选项。 |

