---
title: "FileCompatibilityMode"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 5250
url: /zh/python-net/aspose.email/filecompatibilitymode/
---

## FileCompatibilityMode enumeration

定义内部转换，<br/>            在加载 <br/>            或保存消息时必须执行的转换。<br/>            默认情况下，CR 不会被替换为 CRLF，<br/>            Tnef 附件不会被保存。

## Members
| 成员名称 | 描述 |
| :- | :- |
| 无 | 未设置任何值。 |
| ALLOW_CR_ONLY | 显示强制将换行符替换为 CRLF 的必要性 <br/>            。 |
| PRESERVE_TNEF_ATTACHMENTS | 控制 TNEF 附件的保存行为。<br/>            此选项影响在加载时已解码的 winmail.dat TNEF 附件（如果存在）的消息。<br/>            如果设置了此选项，先前已解码并提取的 TNEF 将在保存消息时再次编码并打包回 winmail.dat 附件。<br/>            默认情况下未设置此选项。 |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

