---
title: Class PhoneNumber
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.PhoneNumber class. Represents a phone number with additional properties such as category and preference
type: docs
weight: 18450
url: /net/aspose.email.personalinfo/phonenumber/
---
## PhoneNumber class

Represents a phone number with additional properties such as category and preference.

```csharp
public class PhoneNumber : IComparable<PhoneNumber>, IEquatable<PhoneNumber>
```

## Constructors

| Name | Description |
| --- | --- |
| [PhoneNumber](phonenumber/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Category](../../aspose.email.personalinfo/phonenumber/category/) { get; set; } | Gets or sets the category of this entry. |
| [Number](../../aspose.email.personalinfo/phonenumber/number/) { get; set; } | Gets or sets the phone number. |
| [Prefered](../../aspose.email.personalinfo/phonenumber/prefered/) { get; set; } | Gets or sets a value which defines whether this entry is the preferred one of its category. |

## Methods

| Name | Description |
| --- | --- |
| [CompareTo](../../aspose.email.personalinfo/phonenumber/compareto/)(PhoneNumber) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| override [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals_2)(object) | Determines whether the specified Object is equal to the current Object. |
| [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals)(PhoneNumber) | Determines whether the specified Object is equal to the current Object. |
| [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals_1)(PhoneNumber, PhoneNumber) | Determines whether the specified object instances are considered equal. |
| override [GetHashCode](../../aspose.email.personalinfo/phonenumber/gethashcode/#gethashcode)() | GetHashCode returns a hash function for this object. |
| virtual [GetHashCode](../../aspose.email.personalinfo/phonenumber/gethashcode/#gethashcode_1)(PhoneNumber) | GetHashCode returns a hash function for specified object. |
| override [ToString](../../aspose.email.personalinfo/phonenumber/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/phonenumber/op_equality/) | Determines whether the specified objects are equal. |
| [operator !=](../../aspose.email.personalinfo/phonenumber/op_inequality/) | Determines whether the specified objects are not equal. |

## Remarks

This class provides properties to classify phone numbers by category (e.g., work, home, mobile, fax) and to mark a phone number as preferred. Use [`Number`](./number/) to store the actual phone number and [`Category`](./category/) to specify its type.

Use this class to manage phone numbers in contact information, particularly when working with [`PhoneNumbers`](../contact/phonenumbers/) or [`PhoneNumberList`](../phonenumberlist/).

## Examples

[C#]

```csharp
// Create phone numbers with different categories
var workPhone = new PhoneNumber();
workPhone.Number = "+1 (555) 123-4567";
workPhone.Category = PhoneNumberCategory.Work;
workPhone.Prefered = true;

var mobilePhone = new PhoneNumber();
mobilePhone.Number = "+1 (555) 987-6543";
mobilePhone.Category = PhoneNumberCategory.Mobile;
mobilePhone.Prefered = false;

// Add to contact
var contact = new Contact();
contact.PhoneNumbers.Add(workPhone);
contact.PhoneNumbers.Add(mobilePhone);
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


