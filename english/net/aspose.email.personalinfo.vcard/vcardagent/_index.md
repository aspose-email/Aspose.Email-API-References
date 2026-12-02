---
title: Class VCardAgent
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardAgent class. Represents the agent property of a vCard AGENT another person who acts on behalf of the contact such as an assistant or a secretary
type: docs
weight: 18550
url: /net/aspose.email.personalinfo.vcard/vcardagent/
---
## VCardAgent class

Represents the agent property of a vCard (AGENT): another person who acts on behalf of the contact, such as an assistant or a secretary.

```csharp
public sealed class VCardAgent
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardAgent](vcardagent/)() | Initializes a new instance of the `VCardAgent` class with no agent set. |

## Properties

| Name | Description |
| --- | --- |
| [AgentCard](../../aspose.email.personalinfo.vcard/vcardagent/agentcard/) { get; set; } | Gets or sets the vCard of the agent, embedded in this one. |
| [Uri](../../aspose.email.personalinfo.vcard/vcardagent/uri/) { get; set; } | Gets or sets the address the vCard of the agent is stored at. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardagent/valuelocation/) { get; set; } | Gets or sets whether the agent is described by an embedded vCard or by a reference to one. |

## Remarks

The agent of a contact is held in [`Agent`](../vcardorganization/agent/), which [`Organization`](../vcardcontact/organization/) exposes.

The agent is described either by a vCard of its own, embedded in this one and available in [`AgentCard`](./agentcard/), or by an address that points at such a vCard, in [`Uri`](./uri/). [`ValueLocation`](./valuelocation/) says which of the two applies.

## Examples

[C#]

```csharp
var agent = new VCardAgent();
agent.ValueLocation = VCardValueLocation.URI;
agent.Uri = "https://www.company.com/assistant.vcf";
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


