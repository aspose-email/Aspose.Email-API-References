---
title: "类 FolderOutputHandler"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.LowCode.FolderOutputHandler 类。IOutputHandler 的实现，将输出流写入指定文件夹中的文件。"
type: docs
weight: 16560
url: /zh/net/aspose.email.lowcode/folderoutputhandler/
---
## FolderOutputHandler class

[`IOutputHandler`](../ioutputhandler/) 的实现，将输出流写入指定文件夹中的文件。

```csharp
public class FolderOutputHandler : IOutputHandler
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FolderOutputHandler](folderoutputhandler/)(string) | 使用指定的输出文件夹路径初始化 `FolderOutputHandler` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Path](../../aspose.email.lowcode/folderoutputhandler/path/) { get; set; } | 获取或设置将写入输出文件的目标文件夹路径。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddOutputStream](../../aspose.email.lowcode/folderoutputhandler/addoutputstream/#addoutputstream_1)(string, Action&lt;Stream&gt;) |  |
| [AddOutputStream](../../aspose.email.lowcode/folderoutputhandler/addoutputstream/#addoutputstream)(string, Func&lt;Stream, Task&gt;) |  |

## 示例

示例用法：

```csharp
var outputHandler = new FolderOutputHandler("C:\\Output");
await outputHandler.AddOutputStream("example.txt", async stream =>
{
    using var writer = new StreamWriter(stream);
    await writer.WriteLineAsync("Hello from async!");
});

outputHandler.AddOutputStream("example_sync.txt", stream =>
{
    using var writer = new StreamWriter(stream);
    writer.WriteLine("Hello from sync!");
});
```

### 另请参见

* interface [IOutputHandler](../ioutputhandler/)
* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)


