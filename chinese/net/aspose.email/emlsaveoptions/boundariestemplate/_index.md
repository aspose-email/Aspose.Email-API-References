---
title: "EmlSaveOptions.BoundariesTemplate"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmlSaveOptions 属性。获取或设置消息 MIME 边界的模板，null 表示使用默认生成的边界"
type: docs
weight: 20
url: /zh/net/aspose.email/emlsaveoptions/boundariestemplate/
---
## EmlSaveOptions.BoundariesTemplate property

获取或设置消息的 MIME 边界模板；`null`（默认）使用生成的边界。

```csharp
public string BoundariesTemplate { get; set; }
```

## 备注

在模板中，`{#}` 将被替换为边界的编号，`{guid}` 将被替换为 GUID。

## 示例

示例：boundary--{#}-{guid}

### 另请参见

* class [EmlSaveOptions](../)
* namespace [Aspose.Email](../../emlsaveoptions/)
* assembly [Aspose.Email](../../../)


