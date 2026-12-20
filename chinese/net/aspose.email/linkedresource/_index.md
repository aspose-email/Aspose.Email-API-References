---
title: "类 LinkedResource"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.LinkedResource 类。表示一种嵌入式资源，例如图像或文件，可由电子邮件消息中的 AlternateView 引用。链接资源通常用于使用 ContentID 引用将图像、字体或其他资产直接嵌入 HTML 邮件内容中。"
type: docs
weight: 16510
url: /zh/net/aspose.email/linkedresource/
---
## LinkedResource class

表示一种嵌入式资源（例如图像或文件），可由电子邮件消息中的 [`AlternateView`](../alternateview/) 引用。链接资源通常用于使用 Content-ID 引用将图像、字体或其他资产直接嵌入 HTML 邮件内容中。

```csharp
public class LinkedResource : AttachmentBase
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [LinkedResource](linkedresource/#constructor)(Stream) | 使用流的内容初始化 `LinkedResource` 类的新实例。 |
| [LinkedResource](linkedresource/#constructor_3)(string) | 使用文件的内容初始化 `LinkedResource` 类的新实例。 |
| [LinkedResource](linkedresource/#constructor_1)(Stream, ContentType) | 使用流的内容初始化 `LinkedResource` 类的新实例。 |
| [LinkedResource](linkedresource/#constructor_2)(Stream, string) | 使用流的内容初始化 `LinkedResource` 类的新实例。 |
| [LinkedResource](linkedresource/#constructor_4)(string, ContentType) | 使用文件的内容初始化 `LinkedResource` 类的新实例。 |
| [LinkedResource](linkedresource/#constructor_5)(string, string) | 使用文件的内容初始化 `LinkedResource` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ContentDisposition](../../aspose.email/linkedresource/contentdisposition/) { get; } | 获取资源的 `Content-Disposition` 头。 |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | 获取或设置该部分的内容 ID，HTML 通过 `cid:` URL 引用它。 |
| [ContentLink](../../aspose.email/linkedresource/contentlink/) { get; set; } | 获取或设置 HTML 用于引用资源的 URI，作为内容 ID 的替代方案。 |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | 获取或设置保存内容的流。 |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | 获取或设置该部分的内容类型：其媒体类型、名称和字符集。 |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | 获取该部分的 MIME 头。 |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | 获取或设置内容的传输编码方式，例如 Base64 或 quoted-printable。 |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | 获取在应用程序运行期间保持不变的该部分标识符。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateLinkedResourceFromString](../../aspose.email/linkedresource/createlinkedresourcefromstring/#createlinkedresourcefromstring)(string) | 从字符串创建链接资源。 |
| static [CreateLinkedResourceFromString](../../aspose.email/linkedresource/createlinkedresourcefromstring/#createlinkedresourcefromstring_1)(string, ContentType) | 从字符串创建链接资源。 |
| static [CreateLinkedResourceFromString](../../aspose.email/linkedresource/createlinkedresourcefromstring/#createlinkedresourcefromstring_2)(string, Encoding, string) | 从字符串创建链接资源。 |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | 释放该部分使用的资源，包括其内容流。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | 将该部分的解码内容保存到流中。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | 将该部分的解码内容保存到文件中。 |

## 备注

链接资源被添加到 [`LinkedResources`](../mailmessage/linkedresources/) 中，并在 HTML 内容中使用 'cid:' 前缀进行引用（例如 &lt;img src='cid:resourceId'&gt;）。它们不同于常规的 [`Attachment`](../attachment/) 对象，因为它们嵌入在消息正文中，而不是作为可下载的附件出现。

## 示例

以下示例展示了如何使用 LinkedResource 将对象嵌入电子邮件中。

[C#]

```csharp
var eml = new MailMessage
{
	From = "AndrewIrwin@from.com",
	To = "SusanMarc@to.com",
	Subject = "This is an email"
};

// 创建纯文本部分，供不支持 HTML 的客户端查看。
var plainView =
	AlternateView.CreateAlternateViewFromString("This is my plain text content", null, "text/plain");

// 创建 HTML 部分。要嵌入图像，需要在 img src 值中使用前缀 'cid'。
// cid 值将映射到链接资源的 Content-Id。因此 <img src='cid:barcode'>
// 将映射到 ContentId 为 'barcode' 的 LinkedResource。
var htmlView =
	AlternateView.CreateAlternateViewFromString("Here is an embedded image.<img src=cid:barcode>", null,
		"text/html");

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


