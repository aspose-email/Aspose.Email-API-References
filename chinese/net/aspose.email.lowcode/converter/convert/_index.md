---
title: "Converter.Convert"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Converter 方法。根据文件扩展名检测电子邮件文件类型，并委托给相应的转换器"
type: docs
weight: 20
url: /zh/net/aspose.email.lowcode/converter/convert/
---
## Converter.Convert method

根据文件扩展名检测电子邮件文件类型，并委托给相应的转换器。

```csharp
public static Task Convert(Stream input, string nameWithExtension, IOutputHandler handler, 
    string outputType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| input | Stream | 表示电子邮件文件的输入流。 |
| nameWithExtension | 字符串 | 文件的原始名称（包括扩展名）。 |
| handler | IOutputHandler | 负责写入转换后文件的输出处理器。 |
| outputType | 字符串 | 所需的输出格式（例如 \"eml\"、\"msg\"、\"html\"）。 |

### 返回值

表示异步转换操作的任务。

## 示例

```csharp
using var input = File.OpenRead("email.msg");
var outputHandler = new FolderOutputHandler("C:\\Output");
await Converter.Convert(input, "email.msg", outputHandler, "eml");
```

### 另请参见

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


