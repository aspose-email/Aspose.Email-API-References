---
title: "Aspose::Email::EmlLoadOptions 类"
linktitle: "EmlLoadOptions"
articleTitle: "EmlLoadOptions"
second_title: "Aspose.Email for C++"
description: "允许在从 Eml 格式加载 MailMessage 时指定附加选项。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/emlloadoptions/
---

## EmlLoadOptions class

**Inherits:** Aspose::Email::LoadOptions

允许在从 Eml 格式加载 MailMessage 时指定附加选项。

以下示例展示了如何将 EML 转换为 MSG。

```csharp
// 初始化 EmlLoadOptions
    var emlLoadOptions = new EmlLoadOptions()
       {
 PreserveTnefAttachments = true,
               PreserveEmbeddedMessageFormat = true
       };
 
 // 使用 EmlLoadOptions 初始化 MailMessage
 using (MailMessage message = MailMessage.Load("TestEml.eml", emlLoadOptions))
    {
 // 将 EML 转换为 MSG
        message.Save("output.msg", SaveOptions.DefaultMsg);
    }
```

```vb
' Initialize EmlLoadOptions
Dim emlLoadOptions = New EmlLoadOptions() With
{
         .PreserveTnefAttachments = True,
         .PreserveEmbeddedMessageFormat = True
   }
 
' Initialize MailMessage with EmlLoadOptions
Using message As MailMessage = MailMessage.Load("TestEml.eml", emlLoadOptions)
 ' Convert EML to MSG
    message.Save("output.msg", SaveOptions.DefaultMsg)
End Using
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmlLoadOptions](./emlloadoptions/) | 初始化此类的新实例，可用于从 Eml 格式加载 MailMessage。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_PreserveTnefAttachments](./get_preservetnefattachments/) | 控制 TNEF 附件加载行为。默认情况下，该值为 false。 |
| [set_PreserveTnefAttachments](./set_preservetnefattachments/) | 控制 TNEF 附件加载行为。默认情况下，该值为 false。 |

