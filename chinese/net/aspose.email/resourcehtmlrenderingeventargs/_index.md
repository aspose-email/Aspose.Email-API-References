---
title: "类 ResourceHtmlRenderingEventArgs"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.ResourceHtmlRenderingEventArgs 类。提供 ResourceHtmlRendering 事件的数据，指示在 HTML 中如何呈现附件。"
type: docs
weight: 18900
url: /zh/net/aspose.email/resourcehtmlrenderingeventargs/
---
## ResourceHtmlRenderingEventArgs class

提供 [`ResourceHtmlRendering`](../headersformattingoptions/resourcehtmlrendering/) 事件的数据：在 HTML 中如何呈现附件。

```csharp
public class ResourceHtmlRenderingEventArgs : EventArgs
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ResourceHtmlRenderingEventArgs](resourcehtmlrenderingeventargs/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Caption](../../aspose.email/resourcehtmlrenderingeventargs/caption/) { get; set; } | 获取或设置资源显示的标题。 |
| [Exception](../../aspose.email/resourcehtmlrenderingeventargs/exception/) { get; set; } | 获取或设置在渲染资源时出现的异常。 |
| [PathToResourceFile](../../aspose.email/resourcehtmlrenderingeventargs/pathtoresourcefile/) { get; set; } | 获取或设置用于资源的文件路径，可使用 `ResourceRenderingMode.SaveToFile` 或 `ResourceRenderingMode.SubstituteFromFile`。 |
| [ResourceStream](../../aspose.email/resourcehtmlrenderingeventargs/resourcestream/) { get; set; } | 获取或设置要嵌入资源的内容，使用 `ResourceRenderingMode.EmbedIntoHtml`；在其他模式下无效。 |

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


