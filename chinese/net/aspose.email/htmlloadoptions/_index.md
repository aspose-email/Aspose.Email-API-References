---
title: "类 HtmlLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "`Aspose.Email.HtmlLoadOptions` 类。提供控制 MailMessage 实例如何从 HTML 格式加载的选项。此类允许您指定资源路径并在将 HTML 消息转换为 MailMessage 对象时控制纯文本视图的生成。"
type: docs
weight: 16410
url: /zh/net/aspose.email/htmlloadoptions/
---
## HtmlLoadOptions class

提供控制 [`MailMessage`](../mailmessage/) 实例如何从 HTML 格式加载的选项。此类允许您指定资源路径并在将 HTML 消息转换为 MailMessage 对象时控制纯文本视图的生成。

```csharp
public class HtmlLoadOptions : LoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [HtmlLoadOptions](htmlloadoptions/)() | 使用默认选项初始化 `HtmlLoadOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | 获取此选项对象加载的格式，由其类决定：EML、MSG、MHTML、HTML 等。 |
| [PathToResources](../../aspose.email/htmlloadoptions/pathtoresources/) { get; set; } | 获取或设置解析 HTML 中图像和其他资源相对路径时所依据的文件夹。 |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | 获取或设置用于主题和正文的编码，无论消息声明为何。默认值为 `null`：使用声明的编码。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示加载时嵌入的消息是否保留其原始格式（EML 或 MSG）。默认值为 `false`。 |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在加载已签名的消息时是否移除数字签名。 |
| [ShouldAddPlainTextView](../../aspose.email/htmlloadoptions/shouldaddplaintextview/) { get; set; } | 获取或设置一个值，指示是否向消息添加正文的纯文本版本。默认值为 `false`。 |

## 备注

使用此类与 [`Load`](../mailmessage/load/) 一起加载 HTML 文件并将其转换为 MailMessage 对象。[`PathToResources`](./pathtoresources/) 属性允许加载 HTML 中引用的外部资源（图像、CSS），而 [`ShouldAddPlainTextView`](./shouldaddplaintextview/) 控制是否自动生成纯文本备用视图。

## 示例

以下示例展示了如何加载 HTML 文件并保留外部资源。

[C#]

```csharp
// 创建带有资源路径的 HTML 加载选项
var loadOptions = new HtmlLoadOptions()
{
    PathToResources = "C:\\resources\\",
    ShouldAddPlainTextView = true
};

// 加载 HTML 文件
using (MailMessage message = MailMessage.Load("sample.html", loadOptions))
{
    // 转换为 EML 格式
    message.Save("output.eml", SaveOptions.DefaultEml);
}
```

[Visual Basic]

```csharp
' Create HTML load options with path to resources
Dim loadOptions As New HtmlLoadOptions() With {
    .PathToResources = "C:\resources\",
    .ShouldAddPlainTextView = True
}

' Load HTML file
Using message As MailMessage = MailMessage.Load("sample.html", loadOptions)
    ' Convert to EML format
    message.Save("output.eml", SaveOptions.DefaultEml)
End Using
```

### 另请参见

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


