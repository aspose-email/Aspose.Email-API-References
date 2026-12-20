---
title: "类 MhtSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MhtSaveOptions 类。提供控制 MailMessage 实例保存为 MHTML 格式的选项。此类允许您在将电子邮件消息转换为 MHTML（MIME HTML）文件时，自定义 MHTML 输出格式、附件处理、标头保留和资源渲染行为。"
type: docs
weight: 18080
url: /zh/net/aspose.email/mhtsaveoptions/
---
## MhtSaveOptions class

提供控制 [`MailMessage`](../mailmessage/) 实例保存为 MHTML 格式的选项。此类允许您在将电子邮件消息转换为 MHTML（MIME HTML）文件时，自定义 MHTML 输出格式、附件处理、标头保留和资源渲染行为。

```csharp
public class MhtSaveOptions : HeadersFormattingOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MhtSaveOptions](mhtsaveoptions/)() | 使用默认选项初始化 `MhtSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AfterHeadersFormat](../../aspose.email/headersformattingoptions/afterheadersformat/) { get; set; } | 获取或设置标题块之后写入的 HTML。 |
| [BeforeHeadersFormat](../../aspose.email/headersformattingoptions/beforeheadersformat/) { get; set; } | 获取或设置标题块之前写入的 HTML。 |
| [CheckBodyContentEncoding](../../aspose.email/mhtsaveoptions/checkbodycontentencoding/) { get; set; } | 获取或设置一个值，指示在保存之前是否检查 HTML 正文的编码。默认值为 `false`。 |
| [CssStyles](../../aspose.email/headersformattingoptions/cssstyles/) { get; set; } | 获取或设置添加到输出的额外 CSS 样式。 |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | 获取或设置在保存过程中调用的处理程序。 |
| [DefaultHeaderFormat](../../aspose.email/headersformattingoptions/defaultheaderformat/) { get; set; } | 获取或设置标题行的 HTML 格式，该格式用于构建 [`FormatTemplates`](../headersformattingoptions/formattemplates/) 中每个标题的模板；`{0}` 代表标题的名称。 |
| [DefaultPageHeaderFormat](../../aspose.email/headersformattingoptions/defaultpageheaderformat/) { get; set; } | 获取或设置页面标题的 HTML 格式。 |
| [ExtractHTMLBodyResourcesAsAttachments](../../aspose.email/headersformattingoptions/extracthtmlbodyresourcesasattachments/) { get; set; } | 获取或设置一个值，指示 HTML 正文的资源（如图像）是否也写入为附件。默认值为 `false`。 |
| [FormatTemplates](../../aspose.email/headersformattingoptions/formattemplates/) { get; } | 获取各个标题的格式，键为 [`MhtTemplateName`](../mhttemplatename/) 中的名称。 |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | 获取或设置选项保存的格式。 |
| [MhtFormatOptions](../../aspose.email/mhtsaveoptions/mhtformatoptions/) { get; set; } | Gets or sets options for the MHTML output. The default is `MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments`. |
| [PreserveOriginalBoundaries](../../aspose.email/mhtsaveoptions/preserveoriginalboundaries/) { get; set; } | 获取或设置一个值，指示是否保留原始消息的 MIME 边界。默认值为 `false`。 |
| [PreserveOriginalDate](../../aspose.email/mhtsaveoptions/preserveoriginaldate/) { get; set; } | 获取或设置一个值，指示是否保留消息的原始日期。默认值为 `true`。 |
| [RenderedContactFields](../../aspose.email/headersformattingoptions/renderedcontactfields/) { get; set; } | 获取或设置为联系人写入的联系字段组。默认值为 `ContactFieldsSet.AllExisting`。 |
| [RenderingHeaders](../../aspose.email/headersformattingoptions/renderingheaders/) { get; } | 获取按顺序写入输出的标题，名称来源于 [`MhtTemplateName`](../mhttemplatename/)。默认情况下：From、Sent、To、Cc、Bcc、Subject、Attachments、Importance 和 Categories。 |
| [SaveAllHeaders](../../aspose.email/mhtsaveoptions/saveallheaders/) { get; set; } | 获取或设置一个值，指示是否将消息的所有标头写入输出。默认值为 `false`。 |
| [SaveAttachments](../../aspose.email/mhtsaveoptions/saveattachments/) { get; set; } | 获取或设置一个值，指示是否将附件保存到 MHTML 文件中。 |
| [SavedHeaders](../../aspose.email/mhtsaveoptions/savedheaders/) { get; } | 获取保留在 MHTML 文件的 MIME 标头中的消息标头；其他标头将被丢弃。默认情况下列表为空。 |
| [SkipInlineImages](../../aspose.email/mhtsaveoptions/skipinlineimages/) { get; set; } | 获取或设置一个值，指示是否在输出中省略内联图像。默认值为 `false`。 |
| [Timeout](../../aspose.email/headersformattingoptions/timeout/) { get; set; } | 获取或设置消息格式化的时间限制（毫秒）。默认值为 3000（3 秒）。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [ResourceHtmlRendering](../../aspose.email/headersformattingoptions/resourcehtmlrendering/) | 在每个渲染到 HTML 的附件上触发；设置事件参数的属性以提供要使用的内容、文件或标题。 |
| event [TimeoutReached](../../aspose.email/headersformattingoptions/timeoutreached/) | 当消息格式化时间超过 [`Timeout`](../headersformattingoptions/timeout/) 时触发。 |

## 备注

使用此类与 [`Save`](../mailmessage/save/) 一起将消息保存为 MHTML 格式。MHTML 是一种将 HTML 内容和嵌入资源合并为单个文件的网页存档格式。[`MhtFormatOptions`](./mhtformatoptions/) 属性控制格式选项，[`SaveAttachments`](./saveattachments/) 决定是否包含附件，[`SavedHeaders`](./savedheaders/) 允许您指定要包含在输出中的自定义标头。

## 示例

以下示例展示了如何将 MailMessage 保存为 MHTML。

[C#]

```csharp
var eml = MailMessage.Load("Message.eml");
eml.Save("target.mthml", SaveOptions.DefaultMhtml);
```

[Visual Basic]

```csharp
Dim eml = MailMessage.Load("Message.eml")
eml.Save("target.mthml", SaveOptions.DefaultMhtml)
```

### 另请参见

* class [HeadersFormattingOptions](../headersformattingoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


