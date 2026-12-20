---
title: "Converter.ConvertToMsg"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Converter 方法。将电子邮件消息转换为 MSG 格式"
type: docs
weight: 80
url: /zh/net/aspose.email.lowcode/converter/converttomsg/
---
## Converter.ConvertToMsg method

将电子邮件消息转换为 MSG 格式。

```csharp
public static Task ConvertToMsg(Stream input, string nameWithExtension, IOutputHandler handler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| input | Stream | 电子邮件输入流。 |
| nameWithExtension | 字符串 | 原始文件名。 |
| handler | IOutputHandler | 将接收 .msg 文件的输出处理器。 |

### 返回值

已完成的任务。

## 示例

```csharp
using var input = File.OpenRead("message.eml");
var handler = new FolderOutputHandler("C:\\Output");
await Converter.ConvertToMsg(input, "message.eml", handler);
```

### 另请参见

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


