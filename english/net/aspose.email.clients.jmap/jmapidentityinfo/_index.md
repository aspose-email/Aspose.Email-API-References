---
title: Class JmapIdentityInfo
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Clients.Jmap.JmapIdentityInfo class. A sending identity name/email/replyTo used as the From when submitting mail analogous to configuring a MailAddress  display name on Asposes SmtpClient
type: docs
weight: 15650
url: /net/aspose.email.clients.jmap/jmapidentityinfo/
---
## JmapIdentityInfo class

A sending identity (name/email/replyTo used as the From when submitting mail); analogous to configuring a MailAddress + display name on Aspose's SmtpClient.

```csharp
public class JmapIdentityInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [JmapIdentityInfo](jmapidentityinfo/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Bcc](../../aspose.email.clients.jmap/jmapidentityinfo/bcc/) { get; } | Optional list of blind carbon copy (BCC) addresses. |
| [Email](../../aspose.email.clients.jmap/jmapidentityinfo/email/) { get; } | The email address for the identity. Required. |
| [HtmlSignature](../../aspose.email.clients.jmap/jmapidentityinfo/htmlsignature/) { get; } | HTML signature appended to outgoing messages. Default is an empty string. |
| [Id](../../aspose.email.clients.jmap/jmapidentityinfo/id/) { get; } | Server-assigned identifier. Omitted when constructing a create payload. |
| [MayDelete](../../aspose.email.clients.jmap/jmapidentityinfo/maydelete/) { get; } | Indicates whether the identity may be deleted. Server-assigned; omitted when constructing a create payload. |
| [Name](../../aspose.email.clients.jmap/jmapidentityinfo/name/) { get; } | The display name for the identity. Default is an empty string. |
| [ReplyTo](../../aspose.email.clients.jmap/jmapidentityinfo/replyto/) { get; } | Optional list of reply-to addresses. |
| [TextSignature](../../aspose.email.clients.jmap/jmapidentityinfo/textsignature/) { get; } | Text signature appended to outgoing messages. Default is an empty string. |

### See Also

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


