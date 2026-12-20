---
title: "MapiAttachment.OpenRead"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiAttachment 方法。打开附件内容以供读取"
type: docs
weight: 180
url: /zh/net/aspose.email.mapi/mapiattachment/openread/
---
## MapiAttachment.OpenRead method

打开附件内容以供读取。

```csharp
public Stream OpenRead()
```

### 返回值

一个独立的、只读的、可定位的流，用于访问附件内容。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 如果附件没有二进制内容。 |

## 备注

对于从流添加的附件，内容按需从源读取，并且不会复制到内存中。每次调用都会返回一个独立的读取器，因此可以同时使用多个读取器。

### 另请参见

* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)


