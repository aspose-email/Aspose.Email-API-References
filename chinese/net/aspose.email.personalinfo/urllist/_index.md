---
title: "类 UrlList"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.UrlList 类。一个用于联系人的 Url 对象集合。"
type: docs
weight: 18540
url: /zh/net/aspose.email.personalinfo/urllist/
---
## UrlList class

一个用于联系人的 [`Url`](../url/) 对象集合。

```csharp
public class UrlList : IList<Url>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [UrlList](urllist/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Blog](../../aspose.email.personalinfo/urllist/blog/) { get; set; } | 获取或设置联系人的博客地址。 |
| [BusinessHomePage](../../aspose.email.personalinfo/urllist/businesshomepage/) { get; set; } | 获取或设置联系人的工作相关站点地址。 |
| [Count](../../aspose.email.personalinfo/urllist/count/) { get; } | 获取 ICollection 中包含的元素数量。 |
| [Ftp](../../aspose.email.personalinfo/urllist/ftp/) { get; set; } | 获取或设置联系人的 FTP 地址。 |
| [HomePage](../../aspose.email.personalinfo/urllist/homepage/) { get; set; } | 获取或设置联系人的主页地址。 |
| [IsReadOnly](../../aspose.email.personalinfo/urllist/isreadonly/) { get; } | 获取一个值，指示列表是否为只读。 |
| [Item](../../aspose.email.personalinfo/urllist/item/) { get; set; } | 获取或设置指定索引处的元素。 |
| [Profile](../../aspose.email.personalinfo/urllist/profile/) { get; set; } | 获取或设置联系人的个人资料页地址。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.personalinfo/urllist/add/)(Url) | 在列表末尾添加一个 URL。 |
| [Clear](../../aspose.email.personalinfo/urllist/clear/)() | 从列表中移除所有项。 |
| [Contains](../../aspose.email.personalinfo/urllist/contains/)(Url) | 确定列表是否包含特定值。 |
| [CopyTo](../../aspose.email.personalinfo/urllist/copyto/)(Url[], int) | 将元素复制到数组中，从特定的数组索引开始。 |
| [GetEnumerator](../../aspose.email.personalinfo/urllist/getenumerator/)() | 返回遍历集合的枚举器。 |
| [IndexOf](../../aspose.email.personalinfo/urllist/indexof/)(Url) | 确定列表中特定项的索引。 |
| [Insert](../../aspose.email.personalinfo/urllist/insert/)(int, Url) | 在指定索引处向列表插入一项。 |
| [Remove](../../aspose.email.personalinfo/urllist/remove/)(Url) | 从列表中移除特定 URL 的第一次出现。 |
| [RemoveAt](../../aspose.email.personalinfo/urllist/removeat/)(int) | 移除指定索引处的列表项。 |

## 备注

此类提供一个强类型的 URL 列表，并带有便捷属性以访问常见类别（Home、Work、Blog、Profile、Ftp）。每个类别可以有一个首选 URL，使用 [`Prefered`](../url/prefered/) 标记为 `true`。

使用 [`Urls`](../contact/urls/) 访问联系人的 URL 集合。

## 示例

[C#]

```csharp
var contact = new Contact();

// 使用便捷属性设置主页
contact.Urls.HomePage = "https://www.johndoe.com";

// 使用便捷属性设置博客
contact.Urls.Blog = "https://blog.johndoe.com";

// 按类别访问 URL
var homePage = contact.Urls.HomePage;
var blog = contact.Urls.Blog;
```

### 另请参见

* class [Url](../url/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


