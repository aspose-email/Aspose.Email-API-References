---
title: "类 Url"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.Url 类。表示带有类别的 URL，例如主页、博客或社交媒体个人资料。"
type: docs
weight: 18520
url: /zh/net/aspose.email.personalinfo/url/
---
## Url class

表示具有其类别的 URL，例如主页、博客或社交媒体个人资料。

```csharp
public class Url : IComparable<Url>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Url](url/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Category](../../aspose.email.personalinfo/url/category/) { get; set; } | 获取或设置此条目的类别。 |
| [Href](../../aspose.email.personalinfo/url/href/) { get; set; } | 获取或设置网站的地址。 |
| [Prefered](../../aspose.email.personalinfo/url/prefered/) { get; set; } | 获取或设置一个值，以定义此条目是否为其类别中的首选项。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/url/compareto/)(Url) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。 |
| [Equals](../../aspose.email.personalinfo/url/equals/#equals)(Url) | 确定指定的 Object 是否等于当前的 Object。 |
| [Equals](../../aspose.email.personalinfo/url/equals/#equals_1)(Url, Url) | 确定指定的对象实例是否被视为相等。 |
| override [GetHashCode](../../aspose.email.personalinfo/url/gethashcode/#gethashcode)() | GetHashCode 为此对象返回哈希函数。 |
| virtual [GetHashCode](../../aspose.email.personalinfo/url/gethashcode/#gethashcode_1)(Url) | GetHashCode 为指定的对象返回哈希函数。 |
| override [ToString](../../aspose.email.personalinfo/url/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/url/op_equality/) | 确定指定的对象是否相等。 |
| [operator !=](../../aspose.email.personalinfo/url/op_inequality/) | 确定指定的对象是否不相等。 |

## 备注

此类存储网页地址（URL），并使用[`Category`](./category/)属性对其类型进行分类（例如，主页、博客、LinkedIn），以及使用[`Prefered`](./prefered/)属性标记主要 URL。

在联系信息中使用此类管理网页链接，尤其是在使用[`Urls`](../contact/urls/)或 !:URLList 时。

## 示例

[C#]

```csharp
// 创建具有不同类别的 URL
var homepage = new Url();
homepage.Href = "https://www.johndoe.com";
homepage.Category = UrlCategory.Homepage;
homepage.Prefered = true;

var linkedin = new Url();
linkedin.Href = "https://www.linkedin.com/in/johndoe";
linkedin.Category = UrlCategory.LinkedIn;
linkedin.Prefered = false;

// 添加到联系人
var contact = new Contact();
contact.Urls.Add(homepage);
contact.Urls.Add(linkedin);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


