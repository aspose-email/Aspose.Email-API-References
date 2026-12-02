---
title: Class PostalAddress
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.PostalAddress class. Represents a postal address with properties for street city state country and postal code
type: docs
weight: 18480
url: /net/aspose.email.personalinfo/postaladdress/
---
## PostalAddress class

Represents a postal address with properties for street, city, state, country, and postal code.

```csharp
public class PostalAddress : IComparable<PostalAddress>, IEquatable<PostalAddress>
```

## Constructors

| Name | Description |
| --- | --- |
| [PostalAddress](postaladdress/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Address](../../aspose.email.personalinfo/postaladdress/address/) { get; set; } | Gets or sets the address as a single block of text. |
| [Category](../../aspose.email.personalinfo/postaladdress/category/) { get; set; } | Gets or sets the category of this postal address. |
| [City](../../aspose.email.personalinfo/postaladdress/city/) { get; set; } | Gets or sets the city of the address. |
| [Country](../../aspose.email.personalinfo/postaladdress/country/) { get; set; } | Gets or sets the country of the address. |
| [CountryCode](../../aspose.email.personalinfo/postaladdress/countrycode/) { get; set; } | Gets or sets the country code of the address. |
| [IsMailingAddress](../../aspose.email.personalinfo/postaladdress/ismailingaddress/) { get; set; } | Gets or sets a value which defines whether the address may be used for mailing. |
| [PostalCode](../../aspose.email.personalinfo/postaladdress/postalcode/) { get; set; } | Gets or sets the postal code of the address. |
| [PostOfficeBox](../../aspose.email.personalinfo/postaladdress/postofficebox/) { get; set; } | Gets or sets the post office box of the address. |
| [Prefered](../../aspose.email.personalinfo/postaladdress/prefered/) { get; set; } | Gets or sets a value which defines whether this address is the preferred one of its category. |
| [StateOrProvince](../../aspose.email.personalinfo/postaladdress/stateorprovince/) { get; set; } | Gets or sets the state, province or region of the address. |
| [Street](../../aspose.email.personalinfo/postaladdress/street/) { get; set; } | Gets or sets the street of the address. |

## Methods

| Name | Description |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/postaladdress/compareto/)(PostalAddress) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| override [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals_2)(object) | Determines whether the specified Object is equal to the current Object. |
| [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals)(PostalAddress) | Determines whether the specified address is equal to the current one. |
| [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals_1)(PostalAddress, PostalAddress) | Determines whether the specified object instances are considered equal. |
| override [GetHashCode](../../aspose.email.personalinfo/postaladdress/gethashcode/#gethashcode)() | GetHashCode returns a hash function for this object. |
| virtual [GetHashCode](../../aspose.email.personalinfo/postaladdress/gethashcode/#gethashcode_1)(PostalAddress) | GetHashCode returns a hash function for specified object. |
| override [ToString](../../aspose.email.personalinfo/postaladdress/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/postaladdress/op_equality/) | Determines whether the specified objects are equal. |
| [operator !=](../../aspose.email.personalinfo/postaladdress/op_inequality/) | Determines whether the specified objects are not equal. |

## Remarks

This class provides properties to store complete address information including street address, city, state or province, postal code, country, and country code. Use [`Category`](./category/) to classify the address (e.g., work, home) and [`IsMailingAddress`](./ismailingaddress/) to indicate if it should be used for mail delivery.

Use this class to manage postal addresses in contact information, particularly when working with [`PhysicalAddresses`](../contact/physicaladdresses/) or [`PostalAddressList`](../postaladdresslist/).

## Examples

[C#]

```csharp
// Create postal addresses with different categories
var workAddress = new PostalAddress();
workAddress.Street = "123 Main Street";
workAddress.City = "New York";
workAddress.StateOrProvince = "NY";
workAddress.PostalCode = "10001";
workAddress.Country = "USA";
workAddress.CountryCode = "US";
workAddress.Category = PostalAddressCategory.Work;
workAddress.IsMailingAddress = true;
workAddress.Prefered = true;

// Add to contact
var contact = new Contact();
contact.PhysicalAddresses.Add(workAddress);
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


