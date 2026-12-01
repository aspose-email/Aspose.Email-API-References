---
title: Class VCardContact
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardContact class. Represents a contact read from or written to a vCard VCF file with its properties kept in the groups the vCard format defines
type: docs
weight: 18560
url: /net/aspose.email.personalinfo.vcard/vcardcontact/
---
## VCardContact class

Represents a contact read from, or written to, a vCard (VCF) file, with its properties kept in the groups the vCard format defines.

```csharp
public sealed class VCardContact
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardContact](vcardcontact/)() | Initializes a new, empty instance of the `VCardContact` class. |

## Properties

| Name | Description |
| --- | --- |
| [DeliveryAddresses](../../aspose.email.personalinfo.vcard/vcardcontact/deliveryaddresses/) { get; set; } | Gets or sets the delivery addresses of the contact. |
| [Emails](../../aspose.email.personalinfo.vcard/vcardcontact/emails/) { get; set; } | Gets or sets the email addresses of the contact. |
| [ExplanatoryInfo](../../aspose.email.personalinfo.vcard/vcardcontact/explanatoryinfo/) { get; set; } | Gets or sets the explanatory properties of the contact. |
| [ExtendedProperties](../../aspose.email.personalinfo.vcard/vcardcontact/extendedproperties/) { get; set; } | Gets the properties that the vCard format does not define. |
| [Geo](../../aspose.email.personalinfo.vcard/vcardcontact/geo/) { get; set; } | Gets or sets the geographical position of the contact. |
| [IdentificationInfo](../../aspose.email.personalinfo.vcard/vcardcontact/identificationinfo/) { get; set; } | Gets or sets the identification properties of the contact. |
| [Labels](../../aspose.email.personalinfo.vcard/vcardcontact/labels/) { get; set; } | Gets or sets the delivery addresses of the contact as formatted text. |
| [Mailer](../../aspose.email.personalinfo.vcard/vcardcontact/mailer/) { get; set; } | Gets or sets the email program the contact uses. |
| [Organization](../../aspose.email.personalinfo.vcard/vcardcontact/organization/) { get; set; } | Gets or sets the organization properties of the contact. |
| [Security](../../aspose.email.personalinfo.vcard/vcardcontact/security/) { get; set; } | Gets or sets the security properties of the contact. |
| [TelephoneNumbers](../../aspose.email.personalinfo.vcard/vcardcontact/telephonenumbers/) { get; set; } | Gets or sets the telephone numbers of the contact. |
| [TimeZone](../../aspose.email.personalinfo.vcard/vcardcontact/timezone/) { get; set; } | Gets or sets the time zone the contact lives in. |

## Methods

| Name | Description |
| --- | --- |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load)(Stream) | Reads a `VCardContact` from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0. |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_2)(string) | Reads a `VCardContact` from the specified vCard file. The supported vCard versions are 2.1 and 3.0. |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_1)(Stream, VCardLoadOptions) | Reads a `VCardContact` from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0. |
| static [Load](../../aspose.email.personalinfo.vcard/vcardcontact/load/#load_3)(string, VCardLoadOptions) | Reads a `VCardContact` from the specified vCard file. The supported vCard versions are 2.1 and 3.0. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save)(Stream) | Saves this `VCardContact` to the given stream in vCard format. The supported vCard version is 2.1. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_3)(string) | Saves this `VCardContact` to a vCard file with the default options. The supported vCard version is 2.1. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_1)(Stream, ContactSaveFormat) | Saves this `VCardContact` to the given stream in the specified format, using the default options. The supported save format is vCard. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_2)(Stream, ContactSaveOptions) | Saves this `VCardContact` to the given stream using the specified save options. The supported save options are [`VCardSaveOptions`](../vcardsaveoptions/). |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_4)(string, ContactSaveFormat) | Saves this `VCardContact` to the specified file in the given format, using the default options. The supported save format is vCard. |
| [Save](../../aspose.email.personalinfo.vcard/vcardcontact/save/#save_5)(string, ContactSaveOptions) | Saves this `VCardContact` to a file using the specified save options. The supported save options are [`VCardSaveOptions`](../vcardsaveoptions/). |
| static [IsMultiContacts](../../aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/#ismulticontacts)(Stream) | Checks whether the specified stream holds more than one contact. |
| static [IsMultiContacts](../../aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/#ismulticontacts_1)(string) | Checks whether the specified file holds more than one contact. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple)(Stream) | Reads every contact of a stream that holds several of them. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_2)(string) | Reads every contact of a vCard file that holds several of them. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_1)(Stream, VCardLoadOptions) | Reads every contact of a stream that holds several of them, with the specified options. |
| static [LoadAsMultiple](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/#loadasmultiple_3)(string, VCardLoadOptions) | Reads every contact of a vCard file that holds several of them, with the specified options. |
| static [LoadAsMultipleAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/#loadasmultipleasync)(Stream, VCardLoadOptions, CancellationToken) | Reads every contact of a stream that holds several of them. |
| static [LoadAsMultipleAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/#loadasmultipleasync_1)(string, VCardLoadOptions, CancellationToken) | Reads every contact of a vCard file that holds several of them. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_1)(Stream, CancellationToken) | Reads a `VCardContact` from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_3)(string, CancellationToken) | Reads a `VCardContact` from the specified vCard file. The supported vCard versions are 2.1 and 3.0. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync)(Stream, VCardLoadOptions, CancellationToken) | Reads a `VCardContact` from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0. |
| static [LoadAsync](../../aspose.email.personalinfo.vcard/vcardcontact/loadasync/#loadasync_2)(string, VCardLoadOptions, CancellationToken) | Reads a `VCardContact` from the specified vCard file. The supported vCard versions are 2.1 and 3.0. |

## Remarks

Unlike [`Contact`](../../aspose.email.personalinfo/contact/), which offers one flat set of properties, this class mirrors the structure of the file: the names and photograph are in [`IdentificationInfo`](./identificationinfo/), the employer in [`Organization`](./organization/), the notes and websites in [`ExplanatoryInfo`](./explanatoryinfo/), and the public key in [`Security`](./security/). Use it when the vCard properties themselves matter; use [`Contact`](../../aspose.email.personalinfo/contact/) for everyday work with contact details.

Read a file with [`Load`](./load/), or with [`LoadAsMultiple`](./loadasmultiple/) for a file that holds several contacts — [`IsMultiContacts`](./ismulticontacts/) says which of the two to use. Write a contact back with [`Save`](./save/), passing [`VCardSaveOptions`](../vcardsaveoptions/) to choose the version.

## Examples

This example reads a vCard, changes a detail and saves it as vCard 3.0.

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.IdentificationInfo.DisplayName);
contact.Organization.Title = "Senior Software Developer";

contact.Save("john-doe-v3.vcf", new VCardSaveOptions(VCardVersion.V30));
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


