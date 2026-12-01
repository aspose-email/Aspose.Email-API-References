---
title: Class VCardSecurity
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardSecurity class. Represents the security properties of a vCard the public key of the contact and how widely the vCard may be shared
type: docs
weight: 18750
url: /net/aspose.email.personalinfo.vcard/vcardsecurity/
---
## VCardSecurity class

Represents the security properties of a vCard: the public key of the contact and how widely the vCard may be shared.

```csharp
public sealed class VCardSecurity
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardSecurity](vcardsecurity/)() | Initializes a new instance of the `VCardSecurity` class with no key set. |

## Properties

| Name | Description |
| --- | --- |
| [AccessClass](../../aspose.email.personalinfo.vcard/vcardsecurity/accessclass/) { get; set; } | Gets or sets how widely the vCard may be shared. |
| [Encoding](../../aspose.email.personalinfo.vcard/vcardsecurity/encoding/) { get; set; } | Gets or sets the encoding the key is stored in. |
| [Key](../../aspose.email.personalinfo.vcard/vcardsecurity/key/) { get; set; } | Gets or sets the public key or authentication certificate of the contact. |
| [MediaType](../../aspose.email.personalinfo.vcard/vcardsecurity/mediatype/) { get; set; } | Gets or sets media type of public key. |
| [Type](../../aspose.email.personalinfo.vcard/vcardsecurity/type/) { get; set; } | Gets or sets the type of the public key. |

## Methods

| Name | Description |
| --- | --- |
| [SaveToPEM](../../aspose.email.personalinfo.vcard/vcardsecurity/savetopem/#savetopem)(Stream) | Saves the key to a stream in PEM format. |
| [SaveToPEM](../../aspose.email.personalinfo.vcard/vcardsecurity/savetopem/#savetopem_1)(string) | Saves the key to a file in PEM format. |

## Remarks

This group is reached through [`Security`](../vcardcontact/security/). It gathers the vCard properties KEY and CLASS. Use [`SaveToPEM`](./savetopem/) to write the key out as a certificate file.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

if (contact.Security.Key != null)
{
    contact.Security.SaveToPEM("john-doe.pem");
}
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


