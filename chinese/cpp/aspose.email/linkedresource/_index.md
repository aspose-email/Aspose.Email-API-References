---
title: "Aspose::Email::LinkedResource 类"
linktitle: "LinkedResource"
articleTitle: "LinkedResource"
second_title: "Aspose.Email for C++"
description: "表示消息中的嵌入资源。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/linkedresource/
---

## LinkedResource class

**Inherits:** Aspose::Email::AttachmentBase

表示消息中的嵌入资源。

以下示例展示了如何使用 LinkedResource 将对象嵌入电子邮件中。

```csharp
var eml = new MailMessage
{
    From = "AndrewIrwin@from.com",
 To = "SusanMarc@to.com",
    Subject = "This is an email"
};
 
// 创建纯文本部分，它可被不支持 HTML 的客户端查看。
var plainView =
 AlternateView.CreateAlternateViewFromString("This is my plain text content", null, "text/plain");
 
// 创建 HTML 部分。要嵌入图像，我们需要在 img src 值中使用前缀 'cid'。
// cid 值将映射到链接资源的 Content-Id。因此 <img src='cid:barcode'>
// 将映射到 ContentId 为 'barcode' 的 LinkedResource。
var htmlView =
 AlternateView.CreateAlternateViewFromString("Here is an embedded image.<img src=cid:barcode>", null,
 "text/html");
 
// 创建 LinkedResource（嵌入图像）并将 LinkedResource 添加到相应的视图中
var barcode = new LinkedResource("1.jpg", MediaTypeNames.Image.Jpeg)
{
    ContentId = "barcode"
};
 
eml.LinkedResources.Add(barcode);
eml.AlternateViews.Add(plainView);
eml.AlternateViews.Add(htmlView);
 
eml.Save("EmbeddedImage_out.msg", SaveOptions.DefaultMsgUnicode);
```

```vb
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

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [LinkedResource (8 overloads)](./linkedresource/) | 初始化 LinkedResource 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](./clone/) |  |
| [ConvertToMapiAttachment](./converttomapiattachment/) | 实现 Aspose::Email::AttachmentBase。 |
| [CreateLinkedResourceFromString (3 overloads)](./createlinkedresourcefromstring/) | 从字符串创建链接资源。 |
| [get_ContentDisposition](./get_contentdisposition/) | 获取 Content-Disposition 头部 |
| [get_ContentLink](./get_contentlink/) | 获取资源必须匹配的 URI。 |
| [get_Name](./get_name/) |  |
| [set_ContentLink](./set_contentlink/) | 设置资源必须匹配的 URI。 |

