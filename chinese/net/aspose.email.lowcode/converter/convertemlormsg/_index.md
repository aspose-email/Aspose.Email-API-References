---
title: "Converter.ConvertEmlOrMsg"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Converter 方法。将电子邮件文件转换为特定格式（如果它尚未是该格式）。"
type: docs
weight: 30
url: /zh/net/aspose.email.lowcode/converter/convertemlormsg/
---
## Converter.ConvertEmlOrMsg method

如果电子邮件文件尚未处于该格式，则将其转换为指定格式。

```csharp
public static Task ConvertEmlOrMsg(Stream input, string nameWithExtension, IOutputHandler handler, 
    string outputType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| input | Stream | 电子邮件输入流。 |
| nameWithExtension | 字符串 | 带扩展名的文件名。 |
| handler | IOutputHandler | 用于写入结果的输出处理程序。 |
| outputType | 字符串 | 目标格式（例如 "eml"、"msg"、"html"、"mht"、"mhtml"）。 |

### 返回值

表示异步操作的任务。

## 示例

```csharp
using var input = File.OpenRead("email.eml");
var outputHandler = new FolderOutputHandler("C:\\Converted");
await Converter.ConvertEmlOrMsg(input, "email.eml", outputHandler, "html");
```

### 另请参见

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


