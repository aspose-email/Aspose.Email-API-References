---
title: Class Contact
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.Contact class. Represents the contact information of a person their names company addresses phone numbers email addresses and other personal details
type: docs
weight: 18320
url: /net/aspose.email.personalinfo/contact/
---
## Contact class

Represents the contact information of a person: their names, company, addresses, phone numbers, email addresses and other personal details.

```csharp
public class Contact : IPreferredTextEncodingProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [Contact](contact/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Account](../../aspose.email.personalinfo/contact/account/) { get; set; } | Gets or sets the alias of an address book object, which is an alternative name by which the object can be identified. |
| [AssociatedPersons](../../aspose.email.personalinfo/contact/associatedpersons/) { get; } | Gets the list of people associated with the contact. |
| [Attachments](../../aspose.email.personalinfo/contact/attachments/) { get; } | Gets the files attached to the contact. |
| [CompanyName](../../aspose.email.personalinfo/contact/companyname/) { get; set; } | Gets or sets the name of the company the person works for. |
| [ComputerNetworkName](../../aspose.email.personalinfo/contact/computernetworkname/) { get; set; } | Gets or sets the name of the computer network of the mail user. |
| [CustomerId](../../aspose.email.personalinfo/contact/customerid/) { get; set; } | Gets or sets the customer identifier of the person. |
| [DepartmentName](../../aspose.email.personalinfo/contact/departmentname/) { get; set; } | Gets or sets the name of the department the person works in. |
| [DisplayName](../../aspose.email.personalinfo/contact/displayname/) { get; set; } | Gets or sets the display name of the contact. |
| [EmailAddresses](../../aspose.email.personalinfo/contact/emailaddresses/) { get; } | Gets the list of email addresses of the contact. |
| [Events](../../aspose.email.personalinfo/contact/events/) { get; } | Gets the list of personal events of the contact. |
| [FileAs](../../aspose.email.personalinfo/contact/fileas/) { get; set; } | Gets or sets the name the contact is filed under, which address books use for sorting. |
| [FileAsMapping](../../aspose.email.personalinfo/contact/fileasmapping/) { get; set; } | Gets or sets a value which specifies how to generate and recompute the value of the [`FileAs`](./fileas/) property when other contact name properties change. |
| [FreeBusyLocation](../../aspose.email.personalinfo/contact/freebusylocation/) { get; set; } | Gets or sets the URL from which a client can retrieve the free/busy information of the contact as an iCalendar file. |
| [Gender](../../aspose.email.personalinfo/contact/gender/) { get; set; } | Gets or sets the gender of the person. |
| [GivenName](../../aspose.email.personalinfo/contact/givenname/) { get; set; } | Gets or sets the given name that is a part of the full name of a person. A given name is also known as a personal name, first name, forename, or Christian name. |
| [GovernmentIdNumber](../../aspose.email.personalinfo/contact/governmentidnumber/) { get; set; } | Gets or sets the government identification number of the person. |
| [Hobbies](../../aspose.email.personalinfo/contact/hobbies/) { get; set; } | Gets or sets the hobbies of the person. |
| [Id](../../aspose.email.personalinfo/contact/id/) { get; } | Gets the identification information of the object. |
| [Initials](../../aspose.email.personalinfo/contact/initials/) { get; set; } | Gets or sets the initials of the person. |
| [InstantMessengers](../../aspose.email.personalinfo/contact/instantmessengers/) { get; } | Gets the list of instant messenger addresses of the contact. |
| [JobTitle](../../aspose.email.personalinfo/contact/jobtitle/) { get; set; } | Gets or sets the job title of the person. |
| [Language](../../aspose.email.personalinfo/contact/language/) { get; set; } | Gets or sets the language of the person. |
| [Location](../../aspose.email.personalinfo/contact/location/) { get; set; } | Gets or sets the location of the person. |
| [MiddleName](../../aspose.email.personalinfo/contact/middlename/) { get; set; } | Gets or sets the middle name that is a part of the full name of a person. In some countries people have an additional (middle) name. |
| [Nickname](../../aspose.email.personalinfo/contact/nickname/) { get; set; } | Gets or sets the nickname of the person. |
| [Notes](../../aspose.email.personalinfo/contact/notes/) { get; set; } | Gets or sets the notes about the contact. |
| [NotesFormat](../../aspose.email.personalinfo/contact/notesformat/) { get; set; } | Gets or sets the format of the [`Notes`](./notes/) field. |
| [OfficeLocation](../../aspose.email.personalinfo/contact/officelocation/) { get; set; } | Gets or sets the office location of the person. |
| [OrganizationalIdNumber](../../aspose.email.personalinfo/contact/organizationalidnumber/) { get; set; } | Gets or sets an identifier for the mail user used within their organization. |
| [PhoneNumbers](../../aspose.email.personalinfo/contact/phonenumbers/) { get; } | Gets the list of phone numbers of the contact. |
| [Photo](../../aspose.email.personalinfo/contact/photo/) { get; set; } | Gets or sets the photo of the contact. |
| [PhysicalAddresses](../../aspose.email.personalinfo/contact/physicaladdresses/) { get; } | Gets the list of postal addresses of the contact. |
| [PreferredTextEncoding](../../aspose.email.personalinfo/contact/preferredtextencoding/) { get; set; } | Gets or sets the preferred encoding for all text properties. |
| [Prefix](../../aspose.email.personalinfo/contact/prefix/) { get; set; } | Gets or sets the prefix of a full name, such as Mr. (mister) or Dr. (doctor). |
| [Profession](../../aspose.email.personalinfo/contact/profession/) { get; set; } | Gets or sets the profession of the person. |
| [Suffix](../../aspose.email.personalinfo/contact/suffix/) { get; set; } | Gets or sets the suffix of a full name, such as Jr. (junior) or Sr. (senior). |
| [Surname](../../aspose.email.personalinfo/contact/surname/) { get; set; } | Gets or sets the surname that is a part of the full name of a person. A surname is also known as a family name or last name. |
| [Urls](../../aspose.email.personalinfo/contact/urls/) { get; } | Gets the list of URLs of the contact. |

## Methods

| Name | Description |
| --- | --- |
| [Save](../../aspose.email.personalinfo/contact/save/#save)(Stream) | Saves this `Contact` to the given stream in vCard format. The supported vCard version is 2.1. |
| [Save](../../aspose.email.personalinfo/contact/save/#save_3)(string) | Saves this `Contact` to a vCard file with the default options. The supported vCard version is 2.1. |
| [Save](../../aspose.email.personalinfo/contact/save/#save_1)(Stream, ContactSaveFormat) | Saves this `Contact` to the given stream in the specified format, using the default options. |
| [Save](../../aspose.email.personalinfo/contact/save/#save_2)(Stream, ContactSaveOptions) | Saves this `Contact` to the given stream using the specified save options. |
| [Save](../../aspose.email.personalinfo/contact/save/#save_4)(string, ContactSaveFormat) | Saves this `Contact` to the specified file in the given format, using the default options. The supported save format is vCard. |
| [Save](../../aspose.email.personalinfo/contact/save/#save_5)(string, ContactSaveOptions) | Saves this `Contact` to a file using the specified save options. The supported save options are [`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/). |
| override [ToString](../../aspose.email.personalinfo/contact/tostring/)() | Returns a string that represents the current object. |
| [implicit operator](../../aspose.email.personalinfo/contact/op_implicit/#op_implicit) | Converts a `Contact` to a [`MapiContact`](../../aspose.email.mapi/mapicontact/) object. (2 operators) |

## Remarks

The simple details of the contact, such as [`GivenName`](./givenname/) and [`CompanyName`](./companyname/), are plain properties. The details a person may have several of are kept in collections: [`EmailAddresses`](./emailaddresses/), [`PhoneNumbers`](./phonenumbers/), [`PhysicalAddresses`](./physicaladdresses/), [`Urls`](./urls/), [`InstantMessengers`](./instantmessengers/), [`Events`](./events/) and [`AssociatedPersons`](./associatedpersons/). Each entry in those collections carries a category that says what it is for, such as Home or Work.

Use [`Save`](./save/) to write the contact to a vCard file, and [`Save`](./save/) to control how it is written. A contact converts implicitly to and from [`MapiContact`](../../aspose.email.mapi/mapicontact/), which is the form Outlook uses.

## Examples

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";
contact.CompanyName = "Contoso Ltd";
contact.JobTitle = "Software Developer";

contact.EmailAddresses.Add(new EmailAddress("john.doe@contoso.com")
{
    Category = EmailAddressCategory.Work
});

contact.PhoneNumbers.Add(new PhoneNumber
{
    Number = "+1 555 0100",
    Category = PhoneNumberCategory.Work
});

// Save the contact as a vCard file
contact.Save("john-doe.vcf", new VCardSaveOptions());
```

### See Also

* interface [IPreferredTextEncodingProvider](../../aspose.email/ipreferredtextencodingprovider/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


