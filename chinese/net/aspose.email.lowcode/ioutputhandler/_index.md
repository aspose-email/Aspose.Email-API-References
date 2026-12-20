---
title: "接口 IOutputHandler"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.LowCode.IOutputHandler 接口。定义按名称处理输出流的接口。实现可以将数据写入文件、内存或其他目标。"
type: docs
weight: 16570
url: /zh/net/aspose.email.lowcode/ioutputhandler/
---
## IOutputHandler interface

定义按名称处理输出流的接口。实现可以将数据写入文件、内存或其他目标。

```csharp
public interface IOutputHandler
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddOutputStream](../../aspose.email.lowcode/ioutputhandler/addoutputstream/#addoutputstream_1)(string, Action&lt;Stream&gt;) | 使用同步写入操作添加具名输出流。 |
| [AddOutputStream](../../aspose.email.lowcode/ioutputhandler/addoutputstream/#addoutputstream)(string, Func&lt;Stream, Task&gt;) | 使用异步写入操作添加具名输出流。 |

## 备注

有关基于文件的实现，请参阅 [`FolderOutputHandler`](../folderoutputhandler/)。

## 示例

使用基于文件的处理程序的示例用法：

```csharp
IOutputHandler handler = new FolderOutputHandler("C:\\Output");
await handler.AddOutputStream("example.txt", async stream =>
{
    using var writer = new StreamWriter(stream);
    await writer.WriteLineAsync("Example text");
});
```

### 另请参见

* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)


