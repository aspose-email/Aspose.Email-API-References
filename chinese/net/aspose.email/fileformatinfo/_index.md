---
title: "类 FileFormatInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.FileFormatInfo 类。关于文件格式的信息，由 FileFormatUtil.DetectFileFormat 检测得到。"
type: docs
weight: 16330
url: /zh/net/aspose.email/fileformatinfo/
---
## FileFormatInfo class

由 `FileFormatUtil.DetectFileFormat` 检测到的文件格式信息。

```csharp
public class FileFormatInfo
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [FileFormatType](../../aspose.email/fileformatinfo/fileformattype/) { get; } | 获取检测到的文件格式。 |

## 示例

以下示例展示了如何检测电子邮件消息的文件格式。

[C#]

```csharp
// 检测文件格式并获取检测到的加载格式
FileFormatInfo info = FileFormatUtil.DetectFileFormat("message.msg");
Console.WriteLine("The message format is: " + info.FileFormatType);
```

[Visual Basic]

```csharp
' Detect file format and Gets the detected load format
Dim info As FileFormatInfo = FileFormatUtil.DetectFileFormat("message.msg")
Console.WriteLine("The message format is: " & info.FileFormatType)
```

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


