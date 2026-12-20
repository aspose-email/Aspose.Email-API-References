---
title: "Converter.ConvertToMht"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Converter 方法。将电子邮件消息转换为 MHT 格式"
type: docs
weight: 60
url: /zh/net/aspose.email.lowcode/converter/converttomht/
---
## Converter.ConvertToMht method

将电子邮件消息转换为 MHT 格式。

```csharp
public static Task ConvertToMht(Stream input, string nameWithExtension, IOutputHandler handler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| input | Stream | 电子邮件输入流。 |
| nameWithExtension | 字符串 | 原始文件名。 |
| handler | IOutputHandler | 输出处理程序，将接收 .mht 文件。 |

### 返回值

已完成的任务。

## 示例

```csharp
using var input = File.OpenRead("mail.eml");
var handler = new FolderOutputHandler("C:\\Out");
await Converter.ConvertToMht(input, "mail.eml", handler);
```

### 另请参见

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


