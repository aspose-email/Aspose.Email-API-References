---
title: "IOutputHandler.AddOutputStream"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IOutputHandler 方法。使用异步写入操作添加具名输出流"
type: docs
weight: 10
url: /zh/net/aspose.email.lowcode/ioutputhandler/addoutputstream/
---
## AddOutputStream(string, Func&lt;Stream, Task&gt;) {#addoutputstream}

使用异步写入操作添加具名输出流。

```csharp
public Task AddOutputStream(string name, Func<Stream, Task> writeAction)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 输出流的名称（例如文件名）。 |
| writeAction | Func`2 | 一个向提供的流写入的异步函数。 |

### 返回值

表示异步操作的任务。

### 另请参见

* interface [IOutputHandler](../)
* namespace [Aspose.Email.LowCode](../../ioutputhandler/)
* assembly [Aspose.Email](../../../)

---

## AddOutputStream(string, Action&lt;Stream&gt;) {#addoutputstream_1}

使用同步写入操作添加具名输出流。

```csharp
public void AddOutputStream(string name, Action<Stream> writeAction)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | 字符串 | 输出流的名称（例如文件名）。 |
| writeAction | Action`1 | 一个向提供的流写入的同步操作。 |

### 另请参见

* interface [IOutputHandler](../)
* namespace [Aspose.Email.LowCode](../../ioutputhandler/)
* assembly [Aspose.Email](../../../)


