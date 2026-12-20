---
title: "MapiMessageItemBase.SetBodyRtf"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessageItemBase 方法。设置项目的正文为 RTF 格式，可选择进行压缩"
type: docs
weight: 250
url: /zh/net/aspose.email.mapi/mapimessageitembase/setbodyrtf/
---
## MapiMessageItemBase.SetBodyRtf method

以 RTF 格式设置项目的正文，可选压缩。

```csharp
public void SetBodyRtf(string content, bool compression)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| content | 字符串 | RTF 格式的正文。 |
| compression | 布尔 | `true` 表示将 RTF 正文压缩存储。 |

## 备注

设置值时会同时更新纯文本正文和压缩的 RTF 属性。该值必须是 RTF；若要设置 HTML 或纯文本正文，请使用 [`SetBodyContent`](../setbodycontent/)。将 `null` 或空字符串设置为值会清除两种正文。

### 另请参见

* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)


