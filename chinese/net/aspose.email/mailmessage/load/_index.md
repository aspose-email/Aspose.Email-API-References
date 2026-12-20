---
title: "MailMessage.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。 从文件加载消息。 自动识别 MSG，其他文件均作为 EML 读取。"
type: docs
weight: 20
url: /zh/net/aspose.email/mailmessage/load/
---
## Load(string) {#load_2}

从文件加载消息。自动识别 MSG；其他文件将作为 EML 读取。

```csharp
public static MailMessage Load(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |

### 返回值

已加载的消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | 不支持此数据格式。 |

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

从流加载消息。自动识别 MSG；其他数据将作为 EML 读取。

```csharp
public static MailMessage Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

已加载的消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | 不支持此数据格式。 |

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Load(string, LoadOptions) {#load_3}

按照选项选择的格式从文件加载消息。

```csharp
public static MailMessage Load(string fileName, LoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |
| options | LoadOptions | 这些选项；它们的类选择格式，例如 [`EmlLoadOptions`](../../emlloadoptions/) 或 [`MsgLoadOptions`](../../msgloadoptions/)。 |

### 返回值

已加载的消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null`。 |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | 不支持此数据格式。 |

## 示例

以下示例展示了如何使用加载选项加载 Message。

[C#]

```csharp
// 加载 Eml、html、mhtml、msg 和 dat 文件
MailMessage.Load("Message.eml", new EmlLoadOptions());
MailMessage.Load("description.html", new HtmlLoadOptions());
MailMessage.Load("Message.mhtml", new MhtmlLoadOptions());
MailMessage.Load("Message.msg", new MsgLoadOptions());

// 使用自定义选项加载
var emlLoadOptions = new EmlLoadOptions
{
    PreferredTextEncoding = Encoding.UTF8,
    PreserveTnefAttachments = true
};

MailMessage.Load("description.html", emlLoadOptions);

var htmlLoadOptions = new HtmlLoadOptions
{
    PreferredTextEncoding = Encoding.UTF8,
    ShouldAddPlainTextView = true,
    PathToResources = htmlImagesFolder
};

MailMessage.Load("description.html", htmlLoadOptions);
```

[Visual Basic]

```csharp
' Load Eml, html, mhtml, msg and dat file
Dim mailMessage As MailMessage = MailMessage.Load("Message.eml", New EmlLoadOptions())
MailMessage.Load("description.html", New HtmlLoadOptions())
MailMessage.Load("Message.mhtml", New MhtmlLoadOptions())
MailMessage.Load("Message.msg", New MsgLoadOptions())

' loading with custom options
Dim emlLoadOptions As EmlLoadOptions = New EmlLoadOptions With {
  .PrefferedTextEncoding = Encoding.UTF8,
	.PreserveTnefAttachments = True
}

MailMessage.Load("description.html", emlLoadOptions)

Dim htmlLoadOptions As HtmlLoadOptions = New HtmlLoadOptions With {
	.PrefferedTextEncoding = Encoding.UTF8,
		.ShouldAddPlainTextView = True,
			.PathToResources = htmlImagesFolder
}
				
MailMessage.Load("description.html", emlLoadOptions)
```

### 另请参见

* class [LoadOptions](../../loadoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, LoadOptions) {#load_1}

按照选项选择的格式从流加载消息。

```csharp
public static MailMessage Load(Stream stream, LoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | LoadOptions | 这些选项；它们的类选择格式，例如 [`EmlLoadOptions`](../../emlloadoptions/) 或 [`MsgLoadOptions`](../../msgloadoptions/)。 |

### 返回值

已加载的消息。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | 不支持此数据格式。 |

### 另请参见

* class [LoadOptions](../../loadoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


