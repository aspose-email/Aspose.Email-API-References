---
title: Class UrlCategory
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.UrlCategory class. Represents a category for a URL such as HomePage Blog or Custom
type: docs
weight: 18530
url: /net/aspose.email.personalinfo/urlcategory/
---
## UrlCategory class

Represents a category for a URL, such as HomePage, Blog, or Custom.

```csharp
public class UrlCategory : IEquatable<UrlCategory>
```

## Constructors

| Name | Description |
| --- | --- |
| [UrlCategory](urlcategory/)(string) | Initializes a new instance of the `UrlCategory` class with the 'Custom' category and the specified description. |

## Properties

| Name | Description |
| --- | --- |
| static [Blog](../../aspose.email.personalinfo/urlcategory/blog/) { get; } | Gets the category of a blog of the contact. |
| static [Custom](../../aspose.email.personalinfo/urlcategory/custom/) { get; } | Gets the 'Custom' category with an empty description. |
| static [Ftp](../../aspose.email.personalinfo/urlcategory/ftp/) { get; } | Gets the category of an FTP address of the contact. |
| static [Home](../../aspose.email.personalinfo/urlcategory/home/) { get; } | Gets the category of a personal site of the contact. |
| static [HomePage](../../aspose.email.personalinfo/urlcategory/homepage/) { get; } | Gets the category of the main web page of the contact. |
| static [Profile](../../aspose.email.personalinfo/urlcategory/profile/) { get; } | Gets the category of a URL that points to a profile page, such as a social-network profile. |
| static [Work](../../aspose.email.personalinfo/urlcategory/work/) { get; } | Gets the category of a work-related site of the contact, such as the site of the company they work for. |
| [Description](../../aspose.email.personalinfo/urlcategory/description/) { get; } | Gets the description for the 'Custom' category of a URL. |
| [Value](../../aspose.email.personalinfo/urlcategory/value/) { get; } | Gets the category of a URL. |

## Methods

| Name | Description |
| --- | --- |
| override [Equals](../../aspose.email.personalinfo/urlcategory/equals/#equals_1)(object) | Determines whether the specified object is equal to the current object. |
| virtual [Equals](../../aspose.email.personalinfo/urlcategory/equals/#equals)(UrlCategory) | Determines whether the specified category is equal to the current one. |
| override [GetHashCode](../../aspose.email.personalinfo/urlcategory/gethashcode/)() | Returns a hash code for this object. |
| override [ToString](../../aspose.email.personalinfo/urlcategory/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/urlcategory/op_equality/) | Determines whether the specified categories are equal. |
| [operator !=](../../aspose.email.personalinfo/urlcategory/op_inequality/) | Determines whether the specified categories are not equal. |

## Fields

| Name | Description |
| --- | --- |
| const [BlogValue](../../aspose.email.personalinfo/urlcategory/blogvalue/) | The string value for the 'Blog' category. |
| const [CustomValue](../../aspose.email.personalinfo/urlcategory/customvalue/) | The string value for the 'Custom' category. |
| const [FtpValue](../../aspose.email.personalinfo/urlcategory/ftpvalue/) | The string value for the 'Ftp' category. |
| const [HomePageValue](../../aspose.email.personalinfo/urlcategory/homepagevalue/) | The string value for the 'HomePage' category. |
| const [HomeValue](../../aspose.email.personalinfo/urlcategory/homevalue/) | The string value for the 'Home' category. |
| const [ProfileValue](../../aspose.email.personalinfo/urlcategory/profilevalue/) | The string value for the 'Profile' category. |
| const [WorkValue](../../aspose.email.personalinfo/urlcategory/workvalue/) | The string value for the 'Work' category. |

## Remarks

This class provides predefined category values (Profile, HomePage, Home, Work, Blog, Ftp) and supports custom categories through the constructor. Use the [`Category`](../url/category/) property to specify the category of a URL in a contact.

The predefined categories correspond to common website types used by Microsoft Exchange and other contact management applications.

## Examples

[C#]

```csharp
var contact = new Contact();

// Add URLs with different categories
contact.Urls.Add(new Url { Href = "https://www.company.com", Category = UrlCategory.Work });
contact.Urls.Add(new Url { Href = "https://blog.john-doe.com", Category = UrlCategory.Blog });

// Create a custom category
contact.Urls.Add(new Url
{
    Href = "https://portfolio.john-doe.com",
    Category = new UrlCategory("Portfolio")
});
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


