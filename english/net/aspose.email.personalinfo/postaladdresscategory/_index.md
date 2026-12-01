---
title: Class PostalAddressCategory
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.PostalAddressCategory class. Represents a category for a postal address such as Home or Work
type: docs
weight: 18490
url: /net/aspose.email.personalinfo/postaladdresscategory/
---
## PostalAddressCategory class

Represents a category for a postal address, such as Home or Work.

```csharp
public class PostalAddressCategory : IEquatable<PostalAddressCategory>
```

## Constructors

| Name | Description |
| --- | --- |
| [PostalAddressCategory](postaladdresscategory/)(string) | Initializes a new instance of the `PostalAddressCategory` class with the 'Custom' category and the specified description. |

## Properties

| Name | Description |
| --- | --- |
| static [Custom](../../aspose.email.personalinfo/postaladdresscategory/custom/) { get; } | Gets the 'Custom' category, which marks an address that is neither a home nor a work address. |
| static [Home](../../aspose.email.personalinfo/postaladdresscategory/home/) { get; } | Gets the category of the home address of the contact. |
| static [Work](../../aspose.email.personalinfo/postaladdresscategory/work/) { get; } | Gets the category of the work address of the contact. |
| [Description](../../aspose.email.personalinfo/postaladdresscategory/description/) { get; } | Gets the description for the 'Custom' category of a postal address. |
| [Value](../../aspose.email.personalinfo/postaladdresscategory/value/) { get; } | Gets the category of a postal address. |

## Methods

| Name | Description |
| --- | --- |
| override [Equals](../../aspose.email.personalinfo/postaladdresscategory/equals/#equals_1)(object) | Determines whether the specified object is equal to the current object. |
| virtual [Equals](../../aspose.email.personalinfo/postaladdresscategory/equals/#equals)(PostalAddressCategory) | Determines whether the specified category is equal to the current one. |
| override [GetHashCode](../../aspose.email.personalinfo/postaladdresscategory/gethashcode/)() | Returns a hash code for this object. |
| override [ToString](../../aspose.email.personalinfo/postaladdresscategory/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/postaladdresscategory/op_equality/) | Determines whether the specified categories are equal. |
| [operator !=](../../aspose.email.personalinfo/postaladdresscategory/op_inequality/) | Determines whether the specified categories are not equal. |

## Fields

| Name | Description |
| --- | --- |
| const [CustomValue](../../aspose.email.personalinfo/postaladdresscategory/customvalue/) | The string value for the 'Custom' category. |
| const [HomeValue](../../aspose.email.personalinfo/postaladdresscategory/homevalue/) | The string value for the 'Home' category. |
| const [WorkValue](../../aspose.email.personalinfo/postaladdresscategory/workvalue/) | The string value for the 'Work' category. |

## Remarks

This class provides predefined category values (Home, Work) and supports custom categories through the constructor. Use the [`Category`](../postaladdress/category/) property to specify the category of a postal address in a contact.

The predefined categories correspond to common address types used by Microsoft Exchange and other contact management applications.

## Examples

[C#]

```csharp
// Create postal addresses with different categories
var workAddress = new PostalAddress();
workAddress.Street = "123 Main Street";
workAddress.City = "New York";
workAddress.Category = PostalAddressCategory.Work;

var homeAddress = new PostalAddress();
homeAddress.Street = "456 Oak Avenue";
homeAddress.City = "Los Angeles";
homeAddress.Category = PostalAddressCategory.Home;

// Create a custom category
var customCategory = new PostalAddressCategory("Vacation");
var vacationAddress = new PostalAddress();
vacationAddress.Street = "789 Beach Road";
vacationAddress.City = "Miami";
vacationAddress.Category = customCategory;
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


