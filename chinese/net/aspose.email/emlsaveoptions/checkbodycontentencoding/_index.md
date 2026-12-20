---
title: "EmlSaveOptions.CheckBodyContentEncoding"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmlSaveOptions 属性。获取或设置一个值，指示在保存之前是否检查 HTML 正文的编码。默认值为 false"
type: docs
weight: 30
url: /zh/net/aspose.email/emlsaveoptions/checkbodycontentencoding/
---
## EmlSaveOptions.CheckBodyContentEncoding property

获取或设置一个值，指示在保存之前是否检查 HTML 正文的编码。默认值为 `false`。

```csharp
public bool CheckBodyContentEncoding { get; set; }
```

## 备注

当 `true` 且 HTML 正文声明的编码与 [`BodyEncoding`](../../mailmessage/bodyencoding/) 不同时，[`BodyEncoding`](../../mailmessage/bodyencoding/) 和 [`PreferredTextEncoding`](../../mailmessage/preferredtextencoding/) 均会被设置为 UTF-8。

### 另请参见

* class [EmlSaveOptions](../)
* namespace [Aspose.Email](../../emlsaveoptions/)
* assembly [Aspose.Email](../../../)


