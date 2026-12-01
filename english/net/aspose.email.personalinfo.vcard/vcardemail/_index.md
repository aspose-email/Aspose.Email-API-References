---
title: Class VCardEmail
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardEmail class. Represents the email property of a vCard EMAIL
type: docs
weight: 18600
url: /net/aspose.email.personalinfo.vcard/vcardemail/
---
## VCardEmail class

Represents the email property of a vCard (EMAIL).

```csharp
public sealed class VCardEmail : VCardHeaderInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardEmail](vcardemail/)() | Initializes a new instance of the `VCardEmail` class with no address and no type. |

## Properties

| Name | Description |
| --- | --- |
| [EmailAddress](../../aspose.email.personalinfo.vcard/vcardemail/emailaddress/) { get; set; } | Gets or sets the email address. |
| [EmailType](../../aspose.email.personalinfo.vcard/vcardemail/emailtype/) { get; set; } | Gets or sets the kind of the email address. |
| [Parameters](../../aspose.email.personalinfo.vcard/vcardheaderinfo/parameters/) { get; } | Gets the parameters of the property. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardheaderinfo/valuelocation/) { get; set; } | Gets or sets whether the value of the property is stored in the vCard or referenced from it. |

## Remarks

The email addresses of a contact are held in [`Emails`](../vcardcontact/emails/). Set [`EmailType`](./emailtype/) to say what kind of address it is; the value may combine several kinds.

## Examples

[C#]

```csharp
var email = new VCardEmail();
email.EmailAddress = "john.doe@company.com";
email.EmailType = VCardEmailType.INTERNET | VCardEmailType.PREF;
```

### See Also

* class [VCardHeaderInfo](../vcardheaderinfo/)
* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


