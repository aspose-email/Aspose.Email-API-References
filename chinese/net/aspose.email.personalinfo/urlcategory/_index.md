---
title: "类 UrlCategory"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.UrlCategory 类。表示 URL 的类别，例如 HomePage、Blog 或 Custom。"
type: docs
weight: 18530
url: /zh/net/aspose.email.personalinfo/urlcategory/
---
## UrlCategory class

表示 URL 的类别，例如 HomePage、Blog 或 Custom。

```csharp
public class UrlCategory : IEquatable<UrlCategory>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [UrlCategory](urlcategory/)(string) | 使用 'Custom' 类别和指定的描述初始化 `UrlCategory` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Blog](../../aspose.email.personalinfo/urlcategory/blog/) { get; } | 获取联系人的博客类别。 |
| static [Custom](../../aspose.email.personalinfo/urlcategory/custom/) { get; } | 获取带有空描述的 'Custom' 类别。 |
| static [Ftp](../../aspose.email.personalinfo/urlcategory/ftp/) { get; } | 获取联系人的 FTP 地址类别。 |
| static [Home](../../aspose.email.personalinfo/urlcategory/home/) { get; } | 获取联系人的个人站点类别。 |
| static [HomePage](../../aspose.email.personalinfo/urlcategory/homepage/) { get; } | 获取联系人的主页类别。 |
| static [Profile](../../aspose.email.personalinfo/urlcategory/profile/) { get; } | 获取指向个人资料页的 URL 的类别，例如社交网络个人资料。 |
| static [Work](../../aspose.email.personalinfo/urlcategory/work/) { get; } | 获取联系人的工作相关站点类别，例如其所在公司的站点。 |
| [Description](../../aspose.email.personalinfo/urlcategory/description/) { get; } | 获取 URL 的 'Custom' 类别的描述。 |
| [Value](../../aspose.email.personalinfo/urlcategory/value/) { get; } | 获取 URL 的类别。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Equals](../../aspose.email.personalinfo/urlcategory/equals/#equals_1)(object) | 确定指定的对象是否等于当前对象。 |
| virtual [Equals](../../aspose.email.personalinfo/urlcategory/equals/#equals)(UrlCategory) | 确定指定的类别是否等于当前类别。 |
| override [GetHashCode](../../aspose.email.personalinfo/urlcategory/gethashcode/)() | 返回此对象的哈希码。 |
| override [ToString](../../aspose.email.personalinfo/urlcategory/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/urlcategory/op_equality/) | 确定指定的类别是否相等。 |
| [operator !=](../../aspose.email.personalinfo/urlcategory/op_inequality/) | 确定指定的类别是否不相等。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| const [BlogValue](../../aspose.email.personalinfo/urlcategory/blogvalue/) | ‘Blog’ 类别的字符串值。 |
| const [CustomValue](../../aspose.email.personalinfo/urlcategory/customvalue/) | 'Custom' 类别的字符串值。 |
| const [FtpValue](../../aspose.email.personalinfo/urlcategory/ftpvalue/) | ‘Ftp’ 类别的字符串值。 |
| const [HomePageValue](../../aspose.email.personalinfo/urlcategory/homepagevalue/) | ‘HomePage’ 类别的字符串值。 |
| const [HomeValue](../../aspose.email.personalinfo/urlcategory/homevalue/) | “Home”类别的字符串值。 |
| const [ProfileValue](../../aspose.email.personalinfo/urlcategory/profilevalue/) | ‘Profile’ 类别的字符串值。 |
| const [WorkValue](../../aspose.email.personalinfo/urlcategory/workvalue/) | “Work”类别的字符串值。 |

## 备注

此类提供预定义的类别值（Profile、HomePage、Home、Work、Blog、Ftp），并通过构造函数支持自定义类别。使用[`Category`](../url/category/)属性来指定联系人中 URL 的类别。

预定义的类别对应 Microsoft Exchange 及其他联系人管理应用程序使用的常见网站类型。

## 示例

[C#]

```csharp
var contact = new Contact();

// 添加具有不同类别的 URL
contact.Urls.Add(new Url { Href = "https://www.company.com", Category = UrlCategory.Work });
contact.Urls.Add(new Url { Href = "https://blog.john-doe.com", Category = UrlCategory.Blog });

// 创建自定义类别
contact.Urls.Add(new Url
{
    Href = "https://portfolio.john-doe.com",
    Category = new UrlCategory("Portfolio")
});
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


