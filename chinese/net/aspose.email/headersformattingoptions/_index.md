---
title: "类 HeadersFormattingOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.HeadersFormattingOptions 类。用于将消息保存为 HTML 或 MHTML 时，标题的格式化方式、显示方式以及嵌入资源的呈现方式的选项的基类"
type: docs
weight: 16390
url: /zh/net/aspose.email/headersformattingoptions/
---
## HeadersFormattingOptions class

用于将消息保存为 HTML 或 MHTML 的选项的基类：标题的格式、显示方式以及嵌入资源的渲染方式。

```csharp
public abstract class HeadersFormattingOptions : SaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [HeadersFormattingOptions](headersformattingoptions/)() | 初始化 `HeadersFormattingOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AfterHeadersFormat](../../aspose.email/headersformattingoptions/afterheadersformat/) { get; set; } | 获取或设置标题块之后写入的 HTML。 |
| [BeforeHeadersFormat](../../aspose.email/headersformattingoptions/beforeheadersformat/) { get; set; } | 获取或设置标题块之前写入的 HTML。 |
| [CssStyles](../../aspose.email/headersformattingoptions/cssstyles/) { get; set; } | 获取或设置添加到输出的额外 CSS 样式。 |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | 获取或设置在保存过程中调用的处理程序。 |
| [DefaultHeaderFormat](../../aspose.email/headersformattingoptions/defaultheaderformat/) { get; set; } | 获取或设置标题行的 HTML 格式，该格式用于构建 [`FormatTemplates`](./formattemplates/) 中每个标题的模板；`{0}` 代表标题的名称。 |
| [DefaultPageHeaderFormat](../../aspose.email/headersformattingoptions/defaultpageheaderformat/) { get; set; } | 获取或设置页面标题的 HTML 格式。 |
| [ExtractHTMLBodyResourcesAsAttachments](../../aspose.email/headersformattingoptions/extracthtmlbodyresourcesasattachments/) { get; set; } | 获取或设置一个值，指示 HTML 正文的资源（如图像）是否也写入为附件。默认值为 `false`。 |
| [FormatTemplates](../../aspose.email/headersformattingoptions/formattemplates/) { get; } | 获取各个标题的格式，键为 [`MhtTemplateName`](../mhttemplatename/) 中的名称。 |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | 获取或设置选项保存的格式。 |
| [RenderedContactFields](../../aspose.email/headersformattingoptions/renderedcontactfields/) { get; set; } | 获取或设置为联系人写入的联系字段组。默认值为 `ContactFieldsSet.AllExisting`。 |
| [RenderingHeaders](../../aspose.email/headersformattingoptions/renderingheaders/) { get; } | 获取按顺序写入输出的标题，名称来源于 [`MhtTemplateName`](../mhttemplatename/)。默认情况下：From、Sent、To、Cc、Bcc、Subject、Attachments、Importance 和 Categories。 |
| [Timeout](../../aspose.email/headersformattingoptions/timeout/) { get; set; } | 获取或设置消息格式化的时间限制（毫秒）。默认值为 3000（3 秒）。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [ResourceHtmlRendering](../../aspose.email/headersformattingoptions/resourcehtmlrendering/) | 在每个渲染到 HTML 的附件上触发；设置事件参数的属性以提供要使用的内容、文件或标题。 |
| event [TimeoutReached](../../aspose.email/headersformattingoptions/timeoutreached/) | 当格式化消息的时间超过 [`Timeout`](./timeout/) 时触发。 |

## 备注

使用 [`HtmlSaveOptions`](../htmlsaveoptions/) 或 [`MhtSaveOptions`](../mhtsaveoptions/)。

### 另请参见

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


