---
title: "MapiContact.SetBodyContent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiContact 方法。设置正文内容"
type: docs
weight: 180
url: /zh/net/aspose.email.mapi/mapicontact/setbodycontent/
---
## MapiContact.SetBodyContent method

设置正文的内容。

```csharp
public override void SetBodyContent(string content, BodyContentType contentType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| content | 字符串 | 正文的文本。 |
| contentType | BodyContentType | *content* 的格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *content* 为 `null` 或为空。 |

## 备注

它用于在 RTF、HTML 或纯文本格式下设置正文消息的内容。设置值时，PR_RTF_COMPRESSED、PR_RTF_DECOMPRESSES、PR_BODY 属性的值也会相应更新。注意，在设置 HTML 格式的值后，BodyRtf 属性返回的是在 RTF 中编码的值。

### 另请参见

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


