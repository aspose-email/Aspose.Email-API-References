---
title: Class PostalAddressList
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.PostalAddressList class. A collection of PostalAddress objects for a contact
type: docs
weight: 18500
url: /net/aspose.email.personalinfo/postaladdresslist/
---
## PostalAddressList class

A collection of [`PostalAddress`](../postaladdress/) objects for a contact.

```csharp
public class PostalAddressList : IList<PostalAddress>
```

## Constructors

| Name | Description |
| --- | --- |
| [PostalAddressList](postaladdresslist/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Count](../../aspose.email.personalinfo/postaladdresslist/count/) { get; } | Gets the number of elements contained in the ICollection. |
| [HomeAddress](../../aspose.email.personalinfo/postaladdresslist/homeaddress/) { get; set; } | Gets or sets the home address of the contact. |
| [IsReadOnly](../../aspose.email.personalinfo/postaladdresslist/isreadonly/) { get; } | Gets a value indicating whether the list is read-only. |
| [Item](../../aspose.email.personalinfo/postaladdresslist/item/) { get; set; } | Gets or sets the element at the specified index. |
| [OtherAddress](../../aspose.email.personalinfo/postaladdresslist/otheraddress/) { get; set; } | Gets or sets the address of the contact that is neither a home nor a work address. |
| [WorkAddress](../../aspose.email.personalinfo/postaladdresslist/workaddress/) { get; set; } | Gets or sets the work address of the contact. |

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.personalinfo/postaladdresslist/add/)(PostalAddress) | Adds a postal address to the end of the list. |
| [Clear](../../aspose.email.personalinfo/postaladdresslist/clear/)() | Removes all items from the list. |
| [Contains](../../aspose.email.personalinfo/postaladdresslist/contains/)(PostalAddress) | Determines whether the list contains a specific value. |
| [CopyTo](../../aspose.email.personalinfo/postaladdresslist/copyto/)(PostalAddress[], int) | Copies the elements to an array, starting at a particular array index. |
| [GetEnumerator](../../aspose.email.personalinfo/postaladdresslist/getenumerator/)() | Returns an enumerator that iterates through a collection. |
| [IndexOf](../../aspose.email.personalinfo/postaladdresslist/indexof/)(PostalAddress) | Determines the index of a specific item in the list. |
| [Insert](../../aspose.email.personalinfo/postaladdresslist/insert/)(int, PostalAddress) | Inserts an item to the list at the specified index. |
| [Remove](../../aspose.email.personalinfo/postaladdresslist/remove/)(PostalAddress) | Removes the first occurrence of a specific postal address from the list. |
| [RemoveAt](../../aspose.email.personalinfo/postaladdresslist/removeat/)(int) | Removes the list item at the specified index. |

## Remarks

This class provides a strongly-typed list of postal addresses with convenience properties for accessing common categories (Work, Home). Each category can have one preferred address marked with [`Prefered`](../postaladdress/prefered/) set to `true`.

Use [`PhysicalAddresses`](../contact/physicaladdresses/) to access the postal addresses collection of a contact.

## Examples

[C#]

```csharp
var contact = new Contact();

// Set work address using convenience property
contact.PhysicalAddresses.WorkAddress = new PostalAddress { 
    Street = "123 Main Street", 
    City = "New York" 
};

// Set home address using convenience property
contact.PhysicalAddresses.HomeAddress = new PostalAddress { 
    Street = "456 Oak Avenue", 
    City = "Los Angeles" 
};

// Access addresses by category
var workAddress = contact.PhysicalAddresses.WorkAddress;
var homeAddress = contact.PhysicalAddresses.HomeAddress;
```

### See Also

* class [PostalAddress](../postaladdress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


