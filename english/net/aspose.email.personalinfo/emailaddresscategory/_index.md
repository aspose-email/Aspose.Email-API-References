---
title: Class EmailAddressCategory
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.EmailAddressCategory class. Represents a category for an email address such as Home Work or Custom
type: docs
weight: 18360
url: /net/aspose.email.personalinfo/emailaddresscategory/
---
## EmailAddressCategory class

Represents a category for an email address, such as Home, Work, or Custom.

```csharp
public class EmailAddressCategory : IEquatable<EmailAddressCategory>
```

## Constructors

| Name | Description |
| --- | --- |
| [EmailAddressCategory](emailaddresscategory/)(string) | Initializes a new instance of the `EmailAddressCategory` class with the 'Custom' category and the specified description. |

## Properties

| Name | Description |
| --- | --- |
| static [Custom](../../aspose.email.personalinfo/emailaddresscategory/custom/) { get; } | Gets the category of an email address whose kind none of the predefined categories covers. |
| static [Email](../../aspose.email.personalinfo/emailaddresscategory/email/) { get; } | Gets the generic email category used by Microsoft Exchange, which is not tied to one of the three numbered slots. |
| static [Email1](../../aspose.email.personalinfo/emailaddresscategory/email1/) { get; } | Gets the category of the first of the three email addresses used by Microsoft Exchange. |
| static [Email2](../../aspose.email.personalinfo/emailaddresscategory/email2/) { get; } | Gets the category of the second of the three email addresses used by Microsoft Exchange. |
| static [Email3](../../aspose.email.personalinfo/emailaddresscategory/email3/) { get; } | Gets the category of the third of the three email addresses used by Microsoft Exchange. |
| static [Home](../../aspose.email.personalinfo/emailaddresscategory/home/) { get; } | Gets the category of a personal email address of the contact. |
| static [Work](../../aspose.email.personalinfo/emailaddresscategory/work/) { get; } | Gets the category of a work email address of the contact. |
| [Description](../../aspose.email.personalinfo/emailaddresscategory/description/) { get; } | Gets the description for the 'Custom' category of an email address. |
| [Value](../../aspose.email.personalinfo/emailaddresscategory/value/) { get; } | Gets the category of an email address. |

## Methods

| Name | Description |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/emailaddresscategory/equals/#equals)(EmailAddressCategory) | Determines whether the specified category is equal to the current one. |
| override [Equals](../../aspose.email.personalinfo/emailaddresscategory/equals/#equals_1)(object) | Determines whether the specified object is equal to the current object. |
| override [GetHashCode](../../aspose.email.personalinfo/emailaddresscategory/gethashcode/)() | Returns a hash code for this object. |
| override [ToString](../../aspose.email.personalinfo/emailaddresscategory/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/emailaddresscategory/op_equality/) | Determines whether the specified categories are equal. |
| [operator !=](../../aspose.email.personalinfo/emailaddresscategory/op_inequality/) | Determines whether the specified categories are not equal. |

## Fields

| Name | Description |
| --- | --- |
| const [CustomValue](../../aspose.email.personalinfo/emailaddresscategory/customvalue/) | The string value for the 'Custom' category. |
| const [Email1Value](../../aspose.email.personalinfo/emailaddresscategory/email1value/) | The string value for the 'Email1' category. |
| const [Email2Value](../../aspose.email.personalinfo/emailaddresscategory/email2value/) | The string value for the 'Email2' category. |
| const [Email3Value](../../aspose.email.personalinfo/emailaddresscategory/email3value/) | The string value for the 'Email3' category. |
| const [EmailValue](../../aspose.email.personalinfo/emailaddresscategory/emailvalue/) | The string value for the 'Email' category. |
| const [HomeValue](../../aspose.email.personalinfo/emailaddresscategory/homevalue/) | The string value for the 'Home' category. |
| const [WorkValue](../../aspose.email.personalinfo/emailaddresscategory/workvalue/) | The string value for the 'Work' category. |

## Remarks

This class provides predefined category values (Home, Work, Email1-3) and supports custom categories through the constructor. Use the [`Category`](../emailaddress/category/) property to specify the category of an email address in a contact.

The predefined categories correspond to common email address types used by Microsoft Exchange and other contact management applications.

## Examples

[C#]

```csharp
// Create email addresses with different categories
var workEmail = new EmailAddress("john.doe@company.com");
workEmail.Category = EmailAddressCategory.Work;

var personalEmail = new EmailAddress("john.doe@gmail.com");
personalEmail.Category = EmailAddressCategory.Home;

// Create a custom category
var customCategory = new EmailAddressCategory("Client");
var clientEmail = new EmailAddress("client@company.com");
clientEmail.Category = customCategory;
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


