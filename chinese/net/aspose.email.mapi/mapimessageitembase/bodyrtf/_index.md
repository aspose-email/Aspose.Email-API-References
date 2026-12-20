---
title: "MapiMessageItemBase.BodyRtf"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessageItemBase 属性。获取或设置项目的正文，采用 RTF 格式"
type: docs
weight: 50
url: /zh/net/aspose.email.mapi/mapimessageitembase/bodyrtf/
---
## MapiMessageItemBase.BodyRtf property

获取或设置项目的正文（RTF 格式）。

```csharp
public string BodyRtf { get; set; }
```

### Property Value

RTF 正文。

## 备注

设置值时会同时更新纯文本正文和压缩的 RTF 属性。该值必须是 RTF；若要设置 HTML 或纯文本正文，请使用 [`SetBodyContent`](../setbodycontent/)，它会像 Outlook 那样将 HTML 包装在 RTF 中。将 `null` 或空字符串设置为值会清除两种正文。

### 另请参见

* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)


