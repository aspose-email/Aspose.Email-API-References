---
title: "MailMessage.GetHtmlBodyText"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。获取 HTML 正文的文本（不含标记）"
type: docs
weight: 510
url: /zh/net/aspose.email/mailmessage/gethtmlbodytext/
---
## GetHtmlBodyText(bool) {#gethtmlbodytext_1}

获取 HTML 正文的文本，不包括标记。

```csharp
public virtual string GetHtmlBodyText(bool showUrl)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| showUrl | 布尔 | `true` 将在超链接文本后写入其 URL。 |

### 返回值

HTML 正文的文本。

## 示例

以下示例展示如何将电子邮件消息的 HTML 正文获取为纯文本。

[C#]

```csharp
var eml = MailMessage.Load("HtmlWithUrlSample.eml");
var bodyWithUrl = eml.GetHtmlBodyText(true);// body will contain URL
var bodyWithoutUrl = eml.GetHtmlBodyText(false);// body will not contain URL

Console.WriteLine($@"Body with URL: {bodyWithUrl}");
Console.WriteLine($@"Body without URL: {bodyWithoutUrl}");
```

[Visual Basic]

```csharp
Dim eml = MailMessage.Load("HtmlWithUrlSample.eml")
Dim bodyWithUrl = eml.GetHtmlBodyText(True)
Dim bodyWithoutUrl = eml.GetHtmlBodyText(False)

Console.WriteLine($"Body with URL: {bodyWithUrl}")
Console.WriteLine($"Body without URL: {bodyWithoutUrl}")
```

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## GetHtmlBodyText(HyperlinkRenderingCallback) {#gethtmlbodytext}

获取 HTML 正文的文本，不包括标记，并使用自定义方法呈现超链接。

```csharp
public virtual string GetHtmlBodyText(HyperlinkRenderingCallback hyperlinkRenderingCallback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| hyperlinkRenderingCallback | HyperlinkRenderingCallback | 将每个超链接渲染为文本的方法。 |

### 返回值

HTML 正文的文本。

### 另请参见

* delegate [HyperlinkRenderingCallback](../../hyperlinkrenderingcallback/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


