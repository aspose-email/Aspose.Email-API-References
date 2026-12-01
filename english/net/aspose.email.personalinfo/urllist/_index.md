---
title: Class UrlList
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.UrlList class. A collection of Url objects for a contact
type: docs
weight: 18540
url: /net/aspose.email.personalinfo/urllist/
---
## UrlList class

A collection of [`Url`](../url/) objects for a contact.

```csharp
public class UrlList : IList<Url>
```

## Constructors

| Name | Description |
| --- | --- |
| [UrlList](urllist/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Blog](../../aspose.email.personalinfo/urllist/blog/) { get; set; } | Gets or sets the address of the blog of the contact. |
| [BusinessHomePage](../../aspose.email.personalinfo/urllist/businesshomepage/) { get; set; } | Gets or sets the address of the work-related site of the contact. |
| [Count](../../aspose.email.personalinfo/urllist/count/) { get; } | Gets the number of elements contained in the ICollection. |
| [Ftp](../../aspose.email.personalinfo/urllist/ftp/) { get; set; } | Gets or sets the FTP address of the contact. |
| [HomePage](../../aspose.email.personalinfo/urllist/homepage/) { get; set; } | Gets or sets the address of the home page of the contact. |
| [IsReadOnly](../../aspose.email.personalinfo/urllist/isreadonly/) { get; } | Gets a value indicating whether the list is read-only. |
| [Item](../../aspose.email.personalinfo/urllist/item/) { get; set; } | Gets or sets the element at the specified index. |
| [Profile](../../aspose.email.personalinfo/urllist/profile/) { get; set; } | Gets or sets the address of the profile page of the contact. |

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.personalinfo/urllist/add/)(Url) | Adds a URL to the end of the list. |
| [Clear](../../aspose.email.personalinfo/urllist/clear/)() | Removes all items from the list. |
| [Contains](../../aspose.email.personalinfo/urllist/contains/)(Url) | Determines whether the list contains a specific value. |
| [CopyTo](../../aspose.email.personalinfo/urllist/copyto/)(Url[], int) | Copies the elements to an array, starting at a particular array index. |
| [GetEnumerator](../../aspose.email.personalinfo/urllist/getenumerator/)() | Returns an enumerator that iterates through a collection. |
| [IndexOf](../../aspose.email.personalinfo/urllist/indexof/)(Url) | Determines the index of a specific item in the list. |
| [Insert](../../aspose.email.personalinfo/urllist/insert/)(int, Url) | Inserts an item to the list at the specified index. |
| [Remove](../../aspose.email.personalinfo/urllist/remove/)(Url) | Removes the first occurrence of a specific URL from the list. |
| [RemoveAt](../../aspose.email.personalinfo/urllist/removeat/)(int) | Removes the list item at the specified index. |

## Remarks

This class provides a strongly-typed list of URLs with convenience properties for accessing common categories (Home, Work, Blog, Profile, Ftp). Each category can have one preferred URL marked with [`Prefered`](../url/prefered/) set to `true`.

Use [`Urls`](../contact/urls/) to access the URLs collection of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();

// Set home page using convenience property
contact.Urls.HomePage = "https://www.johndoe.com";

// Set blog using convenience property
contact.Urls.Blog = "https://blog.johndoe.com";

// Access URLs by category
var homePage = contact.Urls.HomePage;
var blog = contact.Urls.Blog;
```

### See Also

* class [Url](../url/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


