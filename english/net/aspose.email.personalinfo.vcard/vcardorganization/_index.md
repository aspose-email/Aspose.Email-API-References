---
title: Class VCardOrganization
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardOrganization class. Represents the organization properties of a vCard where the contact works what they do there and who acts on their behalf
type: docs
weight: 18710
url: /net/aspose.email.personalinfo.vcard/vcardorganization/
---
## VCardOrganization class

Represents the organization properties of a vCard: where the contact works, what they do there, and who acts on their behalf.

```csharp
public sealed class VCardOrganization
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardOrganization](vcardorganization/)() | Initializes a new instance of the `VCardOrganization` class with no organization set. |

## Properties

| Name | Description |
| --- | --- |
| [Agent](../../aspose.email.personalinfo.vcard/vcardorganization/agent/) { get; set; } | Gets or sets the person who acts on behalf of the contact. |
| [Departments](../../aspose.email.personalinfo.vcard/vcardorganization/departments/) { get; set; } | Gets the units within the organization the contact belongs to. |
| [Logo](../../aspose.email.personalinfo.vcard/vcardorganization/logo/) { get; set; } | Gets or sets the logo of the organization. |
| [Organization](../../aspose.email.personalinfo.vcard/vcardorganization/organization/) { get; set; } | Gets or sets the name of the organization the contact works for. |
| [Role](../../aspose.email.personalinfo.vcard/vcardorganization/role/) { get; set; } | Gets or sets the role the contact plays in the organization. |
| [Title](../../aspose.email.personalinfo.vcard/vcardorganization/title/) { get; set; } | Gets or sets the job title of the contact. |

## Remarks

This group is reached through [`Organization`](../vcardcontact/organization/). It gathers the vCard properties ORG, TITLE, ROLE, LOGO and AGENT.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

Console.WriteLine(contact.Organization.Organization);
Console.WriteLine(contact.Organization.Title);
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


