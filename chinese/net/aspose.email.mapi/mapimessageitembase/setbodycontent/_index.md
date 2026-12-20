---
title: "MapiMessageItemBase.SetBodyContent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessageItemBase 方法。设置项目正文为指定的格式"
type: docs
weight: 240
url: /zh/net/aspose.email.mapi/mapimessageitembase/setbodycontent/
---
## SetBodyContent(string, BodyContentType) {#setbodycontent}

以指定格式设置项目的正文。

```csharp
public virtual void SetBodyContent(string content, BodyContentType contentType)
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

纯文本正文、RTF 正文以及压缩的 RTF 属性都会被更新。设置 HTML 内容后，[`BodyRtf`](../bodyrtf/) 返回该 HTML 包装在 RTF 中。

### 另请参见

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)

---

## SetBodyContent(string, BodyContentType, bool) {#setbodycontent_1}

以指定格式设置项目的正文，可选压缩。

```csharp
public virtual void SetBodyContent(string content, BodyContentType contentType, bool compression)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| content | 字符串 | 正文的文本。 |
| contentType | BodyContentType | *content* 的格式。 |
| compression | 布尔 | `true` 表示将 RTF 正文压缩存储。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *content* 为 `null` 或为空。 |

## 备注

纯文本正文、RTF 正文以及压缩的 RTF 属性都会被更新。设置 HTML 内容后，[`BodyRtf`](../bodyrtf/) 返回该 HTML 包装在 RTF 中。

### 另请参见

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)


