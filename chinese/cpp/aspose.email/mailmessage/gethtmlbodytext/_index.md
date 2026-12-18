---
title: "Aspose::Email::MailMessage::GetHtmlBodyText 方法"
linktitle: "GetHtmlBodyText"
articleTitle: "GetHtmlBodyText"
second_title: "Aspose.Email for C++"
description: "获取消息的 HTML 正文为纯文本。"
type: docs
weight: 620
url: /zh/cpp/aspose.email/mailmessage/gethtmlbodytext/
---

## GetHtmlBodyText (1 of 2) {#gethtmlbodytext_1}

获取消息的 HTML 正文作为纯文本。此方法解析 HtmlBody 属性并返回忽略 HTML 标记的纯文本内容。

**Returns:** virtual System::String Aspose::Email::

```cpp
GetHtmlBodyText(bool showUrl)
```

| 参数 | 描述 |
| --- | --- |
| showUrl | 定义需要在文本中显示 URL。 |

---

## GetHtmlBodyText (2 of 2) {#gethtmlbodytext_2}

获取消息的 HTML 正文为纯文本。

**Returns:** Result string of custom handling rendering of hyperlink.

```cpp
GetHtmlBodyText(Common::Transform::HyperlinkRenderingCallback hyperlinkRenderingCallback)
```

| 参数 | 描述 |
| --- | --- |
| hyperlinkRenderingCallback | 引用用于处理超链接渲染的自定义方法。 |

