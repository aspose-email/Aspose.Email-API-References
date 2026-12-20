---
title: "类 AmpForm"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Amp.AmpForm 类。ampform 扩展允许您在 AMP 文档中创建表单以提交输入字段。"
type: docs
weight: 100
url: /zh/net/aspose.email.amp/ampform/
---
## AmpForm class

amp-form 扩展允许您在 AMP 文档中创建表单，以提交输入字段。

```csharp
public class AmpForm : AmpComponent
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AmpForm](ampform/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Action](../../aspose.email.amp/ampform/action/) { get; set; } | 指定用于处理表单输入的服务器端点。该值必须是 https URL（绝对或相对），且不能是 CDN 链接。 |
| [ActionXhr](../../aspose.email.amp/ampform/actionxhr/) { get; set; } | 指定用于处理表单输入并通过 XMLHttpRequest (XHR) 提交表单的服务器端点。 |
| [Attributes](../../aspose.email.amp/ampcomponent/attributes/) { get; } | AMP 提供一组通用属性，这些属性被扩展到许多 AMP 组件。 |
| [Fallback](../../aspose.email.amp/ampcomponent/fallback/) { get; set; } | 回退是一种约定，允许元素向阅读器传达浏览器不支持该元素的情况。 |
| [Fieldset](../../aspose.email.amp/ampform/fieldset/) { get; } | 字段列表。 |
| [Method](../../aspose.email.amp/ampform/method/) { get; set; } | method 属性告知服务器请求的方法。 |
| [Placeholder](../../aspose.email.amp/ampcomponent/placeholder/) { get; set; } | 带有 placeholder 属性的元素充当父 AMP 元素的占位符。如果指定，占位符元素必须是 AMP 元素的直接子元素。 |
| override [RequiredScript](../../aspose.email.amp/ampform/requiredscript/) { get; } | 必须添加到 head 部分的必需脚本。 |
| [Target](../../aspose.email.amp/ampform/target/) { get; set; } | 指示在提交表单后将表单响应显示在哪里。值必须是 _blank 或 _top。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToAmpHtml](../../aspose.email.amp/ampform/toamphtml/)() | 表示组件的 amp html 版本。 |
| override [ToHtml](../../aspose.email.amp/ampform/tohtml/)() | 表示组件的 html 版本。 |

### 另请参见

* class [AmpComponent](../ampcomponent/)
* namespace [Aspose.Email.Amp](../../aspose.email.amp/)
* assembly [Aspose.Email](../../)


