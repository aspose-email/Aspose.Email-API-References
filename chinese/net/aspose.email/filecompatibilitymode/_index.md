---
title: "枚举 FileCompatibilityMode"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.FileCompatibilityMode 枚举。定义在加载或保存消息时应用的转换。可以组合这些值。"
type: docs
weight: 16310
url: /zh/net/aspose.email/filecompatibilitymode/
---
## FileCompatibilityMode enumeration

定义在加载或保存消息时应用的转换。可以组合这些值。

```csharp
[Flags]
public enum FileCompatibilityMode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 无转换。 |
| AllowCROnly | `1` | 仅为 CR 的换行符将被替换为 CRLF。 |
| PreserveTnefAttachments | `2` | 控制 TNEF 附件的保存行为。此选项影响在加载时已解码（如果存在）的 winmail.dat TNEF 附件的消息。如果设置了此选项，先前已解码并提取的 TNEF 将在保存消息时重新编码并打包回 winmail.dat 附件。默认情况下未设置此选项。 |

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


