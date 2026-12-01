---
title: Class InstantMessengerAddress
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.InstantMessengerAddress class. Represents an instant messenger address with properties for category and preference
type: docs
weight: 18420
url: /net/aspose.email.personalinfo/instantmessengeraddress/
---
## InstantMessengerAddress class

Represents an instant messenger address with properties for category and preference.

```csharp
public class InstantMessengerAddress : IComparable<InstantMessengerAddress>, 
    IEquatable<InstantMessengerAddress>
```

## Constructors

| Name | Description |
| --- | --- |
| [InstantMessengerAddress](instantmessengeraddress/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Address](../../aspose.email.personalinfo/instantmessengeraddress/address/) { get; set; } | Gets or sets the instant messenger address. |
| [Category](../../aspose.email.personalinfo/instantmessengeraddress/category/) { get; set; } | Gets or sets the category of this entry. |
| [Prefered](../../aspose.email.personalinfo/instantmessengeraddress/prefered/) { get; set; } | Gets or sets a value which defines whether this entry is the preferred one of its category. |

## Methods

| Name | Description |
| --- | --- |
| [CompareTo](../../aspose.email.personalinfo/instantmessengeraddress/compareto/)(InstantMessengerAddress) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals)(InstantMessengerAddress) | Determines whether the specified Object is equal to the current Object. |
| override [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals_2)(object) | Determines whether the specified Object is equal to the current Object. |
| [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals_1)(InstantMessengerAddress, InstantMessengerAddress) | Determines whether the specified object instances are considered equal. |
| override [GetHashCode](../../aspose.email.personalinfo/instantmessengeraddress/gethashcode/#gethashcode)() | GetHashCode returns a hash function for this object. |
| [GetHashCode](../../aspose.email.personalinfo/instantmessengeraddress/gethashcode/#gethashcode_1)(InstantMessengerAddress) | GetHashCode returns a hash function for specified object. |
| override [ToString](../../aspose.email.personalinfo/instantmessengeraddress/tostring/)() | Returns a string that represents the current object. |
| [operator ==](../../aspose.email.personalinfo/instantmessengeraddress/op_equality/) | Determines whether the specified objects are equal. |
| [operator !=](../../aspose.email.personalinfo/instantmessengeraddress/op_inequality/) | Determines whether the specified objects are not equal. |

## Remarks

This class stores instant messenger account information with properties to classify the service (e.g., Skype, ICQ, Windows Live) using [`Category`](./category/) and to mark the primary account using [`Prefered`](./prefered/).

Use this class to manage instant messenger contacts in contact information, particularly when working with [`InstantMessengers`](../contact/instantmessengers/) or [`InstantMessengerList`](../instantmessengerlist/).

## Examples

[C#]

```csharp
// Create instant messenger addresses with different categories
var skypeAccount = new InstantMessengerAddress();
skypeAccount.Address = "john.doe.skype";
skypeAccount.Category = InstantMessengerCategory.Skype;
skypeAccount.Prefered = true;

var windowsLive = new InstantMessengerAddress();
windowsLive.Address = "john.doe@hotmail.com";
windowsLive.Category = InstantMessengerCategory.WindowsLive;
windowsLive.Prefered = false;

// Add to contact
var contact = new Contact();
contact.InstantMessengers.Add(skypeAccount);
contact.InstantMessengers.Add(windowsLive);
```

### See Also

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


