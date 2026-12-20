---
title: "类 HtmlSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.HtmlSaveOptions 类。提供用于控制 MailMessage 实例保存为 HTML 格式的选项。此类允许您在将电子邮件消息转换为 HTML 文件时自定义 HTML 输出格式、资源渲染模式和编码行为。"
type: docs
weight: 16420
url: /zh/net/aspose.email/htmlsaveoptions/
---
## HtmlSaveOptions class

提供用于控制 [`MailMessage`](../mailmessage/) 实例保存为 HTML 格式的选项。此类允许您在将电子邮件消息转换为 HTML 文件时自定义 HTML 输出格式、资源渲染模式和编码行为。

```csharp
public class HtmlSaveOptions : HeadersFormattingOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [HtmlSaveOptions](htmlsaveoptions/)() | 使用默认选项初始化 `HtmlSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AfterHeadersFormat](../../aspose.email/headersformattingoptions/afterheadersformat/) { get; set; } | 获取或设置标题块之后写入的 HTML。 |
| [BeforeHeadersFormat](../../aspose.email/headersformattingoptions/beforeheadersformat/) { get; set; } | 获取或设置标题块之前写入的 HTML。 |
| [CheckBodyContentEncoding](../../aspose.email/htmlsaveoptions/checkbodycontentencoding/) { get; set; } | 获取或设置一个值，指示在保存之前是否检查 HTML 正文的编码。默认值为 `false`。 |
| [CssStyles](../../aspose.email/headersformattingoptions/cssstyles/) { get; set; } | 获取或设置添加到输出的额外 CSS 样式。 |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | 获取或设置在保存过程中调用的处理程序。 |
| [DefaultHeaderFormat](../../aspose.email/headersformattingoptions/defaultheaderformat/) { get; set; } | 获取或设置标题行的 HTML 格式，该格式用于构建 [`FormatTemplates`](../headersformattingoptions/formattemplates/) 中每个标题的模板；`{0}` 代表标题的名称。 |
| [DefaultPageHeaderFormat](../../aspose.email/headersformattingoptions/defaultpageheaderformat/) { get; set; } | 获取或设置页面标题的 HTML 格式。 |
| [ExtractHTMLBodyResourcesAsAttachments](../../aspose.email/headersformattingoptions/extracthtmlbodyresourcesasattachments/) { get; set; } | 获取或设置一个值，指示 HTML 正文的资源（如图像）是否也写入为附件。默认值为 `false`。 |
| [FormatTemplates](../../aspose.email/headersformattingoptions/formattemplates/) { get; } | 获取各个标题的格式，键为 [`MhtTemplateName`](../mhttemplatename/) 中的名称。 |
| [HtmlFormatOptions](../../aspose.email/htmlsaveoptions/htmlformatoptions/) { get; set; } | 获取或设置 HTML 输出的选项，例如是否写入标题。默认值为 `HtmlFormatOptions.None`。 |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | 获取或设置选项保存的格式。 |
| [RenderedContactFields](../../aspose.email/headersformattingoptions/renderedcontactfields/) { get; set; } | 获取或设置为联系人写入的联系字段组。默认值为 `ContactFieldsSet.AllExisting`。 |
| [RenderingHeaders](../../aspose.email/headersformattingoptions/renderingheaders/) { get; } | 获取按顺序写入输出的标题，名称来源于 [`MhtTemplateName`](../mhttemplatename/)。默认情况下：From、Sent、To、Cc、Bcc、Subject、Attachments、Importance 和 Categories。 |
| [ResourceRenderingMode](../../aspose.email/htmlsaveoptions/resourcerenderingmode/) { get; set; } | 获取或设置附件和其他资源在 HTML 中的渲染方式。默认值为 `ResourceRenderingMode.EmbedIntoHtml`。 |
| [Timeout](../../aspose.email/headersformattingoptions/timeout/) { get; set; } | 获取或设置消息格式化的时间限制（毫秒）。默认值为 3000（3 秒）。 |
| [UseRelativePathToResources](../../aspose.email/htmlsaveoptions/userelativepathtoresources/) { get; set; } | 获取或设置一个值，指示 HTML 是否使用相对路径而非绝对路径引用已保存到文件的资源。默认值为 `false`。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [ResourceHtmlRendering](../../aspose.email/headersformattingoptions/resourcehtmlrendering/) | 在每个渲染到 HTML 的附件上触发；设置事件参数的属性以提供要使用的内容、文件或标题。 |
| event [TimeoutReached](../../aspose.email/headersformattingoptions/timeoutreached/) | 当消息格式化时间超过 [`Timeout`](../headersformattingoptions/timeout/) 时触发。 |

## 备注

使用此类与 [`Save`](../mailmessage/save/) 一起将消息保存为 HTML 格式。[`HtmlFormatOptions`](./htmlformatoptions/) 属性控制 HTML 格式化选项，而 [`ResourceRenderingMode`](./resourcerenderingmode/) 决定嵌入资源（图像、附件）的处理方式——要么直接嵌入 HTML，要么保存为单独的文件。

## 示例

此示例将消息保存为 HTML，包含标题，并将图像保存到单独的文件夹中。

[C#]

```csharp
var msg = MailMessage.Load("message.eml");

var options = new HtmlSaveOptions
{
    HtmlFormatOptions = HtmlFormatOptions.WriteHeader | HtmlFormatOptions.WriteCompleteEmailAddress,
    // 资源会放到 HTML 文件旁边的 "message_files" 文件夹中
    ResourceRenderingMode = ResourceRenderingMode.SaveToFile,
    UseRelativePathToResources = true
};

msg.Save("message.html", options);
```

[Visual Basic]

```csharp
Dim msg = MailMessage.Load("message.eml")

Dim options = New HtmlSaveOptions With {
    .HtmlFormatOptions = HtmlFormatOptions.WriteHeader Or HtmlFormatOptions.WriteCompleteEmailAddress,
    .ResourceRenderingMode = ResourceRenderingMode.SaveToFile,
    .UseRelativePathToResources = True
}

' the resources go to the "message_files" folder next to the HTML file
msg.Save("message.html", options)
```

### 另请参见

* class [HeadersFormattingOptions](../headersformattingoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


