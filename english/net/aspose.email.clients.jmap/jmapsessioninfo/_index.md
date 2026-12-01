---
title: Class JmapSessionInfo
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Clients.Jmap.JmapSessionInfo class. The JMAP Session resource. Fetched once GET no body from a wellknown URL and cached describes server capabilities accounts and the URL templates used for every subsequent request
type: docs
weight: 15670
url: /net/aspose.email.clients.jmap/jmapsessioninfo/
---
## JmapSessionInfo class

The JMAP Session resource. Fetched once (GET, no body) from a well‑known URL and cached; describes server capabilities, accounts, and the URL templates used for every subsequent request.

```csharp
public sealed class JmapSessionInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [JmapSessionInfo](jmapsessioninfo/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [Accounts](../../aspose.email.clients.jmap/jmapsessioninfo/accounts/) { get; } | Map of account id to account information. |
| [ApiUrl](../../aspose.email.clients.jmap/jmapsessioninfo/apiurl/) { get; } | Endpoint for POSTing JMAP method‑call requests. |
| [Capabilities](../../aspose.email.clients.jmap/jmapsessioninfo/capabilities/) { get; } | Keyed by capability URN, e.g. "urn:ietf:params:jmap:core" → capability settings. |
| [DownloadUrl](../../aspose.email.clients.jmap/jmapsessioninfo/downloadurl/) { get; } | URL template with {accountId},{blobId},{type},{name} placeholders for downloading blobs. |
| [EventSourceUrl](../../aspose.email.clients.jmap/jmapsessioninfo/eventsourceurl/) { get; } | URL template for the push EventSource stream; client stores it but does not open a live stream. |
| [PrimaryAccounts](../../aspose.email.clients.jmap/jmapsessioninfo/primaryaccounts/) { get; } | Capability URN → the account id to use by default for that capability. |
| [State](../../aspose.email.clients.jmap/jmapsessioninfo/state/) { get; } | Opaque string; changes whenever anything in the Session object changes. |
| [UploadUrl](../../aspose.email.clients.jmap/jmapsessioninfo/uploadurl/) { get; } | URL template with {accountId} placeholder; POST target for blob upload. |
| [Username](../../aspose.email.clients.jmap/jmapsessioninfo/username/) { get; } | The username of the authenticated user. |

### See Also

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


