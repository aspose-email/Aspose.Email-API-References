---
title: Class Url
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.Url class. Represents a URL with its category such as a homepage blog or social media profile
type: docs
weight: 18520
url: /net/aspose.email.personalinfo/url/
---
## Url class

Represents a URL with its category, such as a homepage, blog, or social media profile.

```csharp
public class Url : IComparable<Url>
```

## Constructors

| Name | Description |
| --- | --- |
| [Url](url/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Category](../../aspose.email.personalinfo/url/category/) { get; set; } | Gets or sets the category of this entry. |
| [Href](../../aspose.email.personalinfo/url/href/) { get; set; } | Gets or sets the address of the website. |
| [Prefered](../../aspose.email.personalinfo/url/prefered/) { get; set; } | Gets or sets a value which defines whether this entry is the preferred one of its category. |

## Methods

| Name | Description |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/url/compareto/)(Url) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [Equals](../../aspose.email.personalinfo/url/equals/#equals)(Url) | Determines whether the specified Object is equal to the current Object. |
| [Equals](../../aspose.email.personalinfo/url/equals/#equals_1)(Url, Url) | Determines whether the specified object instances are considered equal. |
| override [GetHashCode](../../aspose.email.personalinfo/url/gethashcode/#gethashcode)() | GetHashCode returns a hash function for this object. |
| virtual [GetHashCode](../../aspose.email.personalinfo/url/gethashcode/#gethashcode_1)(Url) | GetHashCode returns a hash function for specified object. |
| override [ToString](../../aspose.email.personalinfo/url/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/url/op_equality/) | Determines whether the specified objects are equal. |
| [operator !=](../../aspose.email.personalinfo/url/op_inequality/) | Determines whether the specified objects are not equal. |

## Remarks

This class stores web addresses (URLs) with properties to classify their type using [`Category`](./category/) (e.g., Homepage, Blog, LinkedIn) and to mark the primary URL using [`Prefered`](./prefered/).

Use this class to manage web links in contact information, particularly when working with [`Urls`](../contact/urls/) or !:URLList.

## Examples

[C#]

```csharp
// Create URLs with different categories
var homepage = new Url();
homepage.Href = "https://www.johndoe.com";
homepage.Category = UrlCategory.Homepage;
homepage.Prefered = true;

var linkedin = new Url();
linkedin.Href = "https://www.linkedin.com/in/johndoe";
linkedin.Category = UrlCategory.LinkedIn;
linkedin.Prefered = false;

// Add to contact
var contact = new Contact();
contact.Urls.Add(homepage);
contact.Urls.Add(linkedin);
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


