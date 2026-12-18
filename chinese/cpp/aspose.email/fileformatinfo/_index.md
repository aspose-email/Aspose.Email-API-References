---
title: "Aspose::Email::FileFormatInfo 类"
linktitle: "FileFormatInfo"
articleTitle: "FileFormatInfo"
second_title: "Aspose.Email for C++"
description: "包含 FileFormatUtil 文件格式检测方法返回的数据。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/fileformatinfo/
---

## FileFormatInfo class

包含 FileFormatUtil 文件格式检测方法返回的数据。

以下示例展示了如何检测电子邮件的文件格式。

```csharp
// 检测文件格式并获取检测到的加载格式
FileFormatInfo info = FileFormatUtil.DetectFileFormat("message.msg");
Console.WriteLine("The message format is: " + info.FileFormatType);
```

```vb
' Detect file format and Gets the detected load format
Dim info As FileFormatInfo = FileFormatUtil.DetectFileFormat("message.msg")
Console.WriteLine("The message format is: " & info.FileFormatType)
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FileFormatInfo](./fileformatinfo/) |  |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_FileFormatType](./get_fileformattype/) | 获取文件格式类型。 |

