---
title: "类 AlternateView"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.AlternateView 类。消息正文的一种表示形式，例如纯文本或 HTML。消息可以携带多种表示，邮件客户端会显示其支持的最佳形式。"
type: docs
weight: 10
url: /zh/net/aspose.email/alternateview/
---
## AlternateView class

消息正文的一种表示形式，例如纯文本或 HTML。消息可以携带多个表示，邮件客户端会显示其支持的最佳版本。

```csharp
public class AlternateView : AttachmentBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AlternateView](alternateview/#constructor)(Stream) | 使用流的内容初始化 `AlternateView` 类的新实例。 |
| [AlternateView](alternateview/#constructor_3)(string) | 使用文件的内容初始化 `AlternateView` 类的新实例。 |
| [AlternateView](alternateview/#constructor_1)(Stream, ContentType) | 使用流的内容初始化 `AlternateView` 类的新实例。 |
| [AlternateView](alternateview/#constructor_2)(Stream, string) | 使用流的内容初始化 `AlternateView` 类的新实例。 |
| [AlternateView](alternateview/#constructor_4)(string, ContentType) | 使用文件的内容初始化 `AlternateView` 类的新实例。 |
| [AlternateView](alternateview/#constructor_5)(string, string) | 使用文件的内容初始化 `AlternateView` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BaseUri](../../aspose.email/alternateview/baseuri/) { get; set; } | 获取或设置用于解析视图内容中相对 URL 的基础 URI。 |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | 获取或设置该部分的内容 ID，HTML 通过 `cid:` URL 引用它。 |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | 获取或设置保存内容的流。 |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | 获取或设置该部分的内容类型：其媒体类型、名称和字符集。 |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | 获取该部分的 MIME 头。 |
| [LinkedResources](../../aspose.email/alternateview/linkedresources/) { get; } | 获取嵌入此视图的资源，例如 HTML 视图通过 `cid:` URL 引用的图像。 |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | 获取或设置内容的传输编码方式，例如 Base64 或 quoted-printable。 |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | 获取在应用程序运行期间保持不变的该部分标识符。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring)(string) | 从字符串创建纯文本视图。 |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring_1)(string, ContentType) | 使用指定的内容类型从字符串创建视图。 |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring_2)(string, ContentType, TransferEncoding) | 使用指定的内容类型和传输编码从字符串创建视图。 |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring_3)(string, Encoding, string) | 使用指定的编码和媒体类型从字符串创建视图。 |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | 释放该部分使用的资源，包括其内容流。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | 将该部分的解码内容保存到流中。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | 将该部分的解码内容保存到文件中。 |

## 备注

使用 [`CreateAlternateViewFromString`](./createalternateviewfromstring/) 从字符串内容创建备用视图。将备用视图添加到 [`AlternateViews`](../mailmessage/alternateviews/) 以将它们包含在消息中。

## 示例

以下示例展示了如何创建并将 AlternateView 添加到 MailMessage。

[C#]

```csharp
var eml = new MailMessage
{
	From = "AndrewIrwin@from.com",
	To = "SusanMarc@to.com",
	Subject = "This is an email"
};

// 创建纯文本部分，供不支持 HTML 的客户端查看。
var plainView = AlternateView.CreateAlternateViewFromString("This is my plain text content", null, "text/plain");

// 创建 HTML 部分。要嵌入图像，需要在 img src 值中使用前缀 'cid'。
// cid 值将映射到链接资源的 Content-Id。因此 <img src='cid:barcode'>
// 将映射到 ContentId 为 'barcode' 的 LinkedResource。
var htmlView = AlternateView.CreateAlternateViewFromString("Here is an embedded image. <img src=cid:barcode>", null, "text/html");

// 创建 LinkedResource（嵌入式图像）并将其添加到相应的视图中。
var barcode = new LinkedResource("1.jpg", MediaTypeNames.Image.Jpeg)
{
	ContentId = "barcode"
};

eml.LinkedResources.Add(barcode);
eml.AlternateViews.Add(plainView);
eml.AlternateViews.Add(htmlView);

eml.Save("EmbeddedImage_out.msg", SaveOptions.DefaultMsgUnicode);
```

[Visual Basic]

```csharp
Dim eml = New MailMessage With {
.From = "AndrewIrwin@from.com",
.[To] = "SusanMarc@to.com",
.Subject = "This is an email"
}

' Create the plain text part It is viewable by those clients that don't support HTML
Dim plainView = AlternateView.CreateAlternateViewFromString("This is my plain text content", Nothing, "text/plain")

' Create the HTML part.To embed images, we need to use the prefix 'cid' in the img src value.
' The cid value will map to the Content-Id of a Linked resource. Thus <img src='cid:barcode'>
' will map to a LinkedResource with a ContentId of 'barcode'.
Dim htmlView = AlternateView.CreateAlternateViewFromString("Here is an embedded image.<img src=cid:barcode>", Nothing, "text/html")

' Create the LinkedResource (embedded image) and Add the LinkedResource to the appropriate view
Dim barcode = New LinkedResource("1.jpg", MediaTypeNames.Image.Jpeg) With {
  .ContentId = "barcode"
	}

eml.LinkedResources.Add(barcode)
eml.AlternateViews.Add(plainView)
eml.AlternateViews.Add(htmlView)
eml.Save("EmbeddedImage_out.msg", SaveOptions.DefaultMsgUnicode)
```

### 另请参见

* class [AttachmentBase](../attachmentbase/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


