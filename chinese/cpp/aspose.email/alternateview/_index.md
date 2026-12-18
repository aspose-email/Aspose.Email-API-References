---
title: "Aspose::Email::AlternateView 类"
linktitle: "AlternateView"
articleTitle: "AlternateView"
second_title: "Aspose.Email for C++"
description: "表示查看消息的格式。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/alternateview/
---

## AlternateView class

**Inherits:** Aspose::Email::AttachmentBase

表示查看消息的格式。

以下示例展示了如何创建并将 AlternateView 添加到 MailMessage。

```csharp
var eml = new MailMessage
{
    From = "AndrewIrwin@from.com",
 To = "SusanMarc@to.com",
    Subject = "This is an email"
};
 
// 创建纯文本部分，它可被不支持 HTML 的客户端查看。
var plainView = AlternateView.CreateAlternateViewFromString("This is my plain text content", null, "text/plain");
 
// 创建 HTML 部分。要嵌入图像，我们需要在 img src 值中使用前缀 'cid'。
// cid 值将映射到链接资源的 Content-Id。因此 <img src='cid:barcode'>
// 将映射到 ContentId 为 'barcode' 的 LinkedResource。
var htmlView = AlternateView.CreateAlternateViewFromString("Here is an embedded image. <img src=cid:barcode>", null, "text/html");
 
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
| [AlternateView (8 overloads)](./alternateview/) | 初始化 AlternateView 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](./clone/) |  |
| [ConvertToMapiAttachment](./converttomapiattachment/) | 实现 Aspose::Email::AttachmentBase。 |
| [CreateAlternateViewFromString (5 overloads)](./createalternateviewfromstring/) | 使用字符串中指定的内容创建 AlternateView。 |
| [Dispose](./dispose/) | 释放非托管资源以及（可选的）托管资源。 |
| [get_BaseUri](./get_baseuri/) | 获取基础 URI。 |
| [get_LinkedResources](./get_linkedresources/) | 获取此备用视图引用的嵌入资源集合。 |
| [set_BaseUri](./set_baseuri/) | 设置基础 URI。 |
| [baseObject](./baseobject/) | 对基础对象的引用 |

