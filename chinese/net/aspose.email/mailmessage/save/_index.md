---
title: "MailMessage.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。将消息保存为 EML 格式的文件，无论文件扩展名为何"
type: docs
weight: 550
url: /zh/net/aspose.email/mailmessage/save/
---
## Save(string) {#save_2}

以 EML 格式将消息保存到文件中，无论文件扩展名是什么。

```csharp
public virtual void Save(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要写入的文件路径。 |

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(string, SaveOptions) {#save_3}

按选项选择的格式将消息保存到文件中。

```csharp
public virtual void Save(string fileName, SaveOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要写入的文件路径。 |
| options | SaveOptions | 这些选项；它们的类选择格式，例如 [`MsgSaveOptions`](../../msgsaveoptions/) 或 [`MhtSaveOptions`](../../mhtsaveoptions/)。 |

## 示例

以下示例展示了如何将电子邮件消息保存为带有嵌入图像的 HTML。

[C#]

```csharp
var fileName = "EmailWithAttachEmbedded.eml";
var eml = MailMessage.Load(fileName);

var options = new HtmlSaveOptions()
{
    ResourceRenderingMode = ResourceRenderingMode.EmbedIntoHtml
};

eml.Save($"{fileName}.html", options);
```

[Visual Basic]

```csharp
Dim fileName = "EmailWithAttachEmbedded.eml"
Dim eml = MailMessage.Load(fileName)

Dim options = New HtmlSaveOptions() With {
    .ResourceRenderingMode = ResourceRenderingMode.EmbedIntoHtml
}

eml.Save($"{fileName}.html", options)
```

### 另请参见

* class [SaveOptions](../../saveoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, SaveOptions) {#save_1}

按照选项选择的格式将消息保存到流。

```csharp
public virtual void Save(Stream stream, SaveOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| options | SaveOptions | 这些选项；它们的类选择格式，例如 [`MsgSaveOptions`](../../msgsaveoptions/) 或 [`MhtSaveOptions`](../../mhtsaveoptions/)。 |

### 另请参见

* class [SaveOptions](../../saveoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

以 EML 格式将消息保存到流中。

```csharp
public virtual void Save(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


