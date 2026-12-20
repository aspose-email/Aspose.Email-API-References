---
title: "类 OutlookCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.OutlookCategory 类。表示用户可以用来对 Outlook 项目（如邮件和事件）进行分组的类别。用户在主列表中定义类别，并可以将一个或多个这些用户自定义的类别应用于项目。https//docs.microsoft.com/enus/graph/api/resources/outlookcategoryviewgraphrest1.0"
type: docs
weight: 14810
url: /zh/net/aspose.email.clients.graph/outlookcategory/
---
## OutlookCategory class

表示用户可以用来对 Outlook 项目（如邮件和事件）进行分组的类别。用户在主列表中定义类别，并可以将一个或多个这些用户定义的类别应用于项目。 https://docs.microsoft.com/en-us/graph/api/resources/outlookcategory?view=graph-rest-1.0

```csharp
public class OutlookCategory
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [OutlookCategory](outlookcategory/#constructor)() | 初始化 `OutlookCategory` 类的新实例。 |
| [OutlookCategory](outlookcategory/#constructor_1)(string, CategoryPreset) | 初始化 `OutlookCategory` 类的新实例。 |
| [OutlookCategory](outlookcategory/#constructor_2)(string, string, CategoryPreset) | 初始化 `OutlookCategory` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Color](../../aspose.email.clients.graph/outlookcategory/color/) { get; set; } | 表示预设颜色常量的字符串，该常量用于描述类别，并映射到 25 种预定义颜色之一。颜色的可能取值为预设常量，例如 None、preset0 和 preset1。每个预设常量进一步映射到一种颜色；实际颜色取决于显示这些类别的 Outlook 客户端。 |
| [DisplayName](../../aspose.email.clients.graph/outlookcategory/displayname/) { get; set; } | 唯一名称，用于标识用户邮箱中的类别。类别创建后，名称不可更改。 |
| [Id](../../aspose.email.clients.graph/outlookcategory/id/) { get; set; } | 类别标识符 |
| [Preset](../../aspose.email.clients.graph/outlookcategory/preset/) { get; set; } | 预设颜色常量用于表征类别，并映射到 25 种预定义颜色之一。每个预设常量进一步映射到一种颜色；实际颜色取决于显示这些类别的 Outlook 客户端。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.clients.graph/outlookcategory/tostring/)() | 返回表示当前对象的字符串。 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


