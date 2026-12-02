---
title: JmapClient.ListMessages
second_title: Aspose.Email for .NET API Reference
description: JmapClient method. Lists a page of message metadata optionally filtered with MailQuery
type: docs
weight: 240
url: /net/aspose.email.clients.jmap/jmapclient/listmessages/
---
## JmapClient.ListMessages method

Lists a page of message metadata, optionally filtered with MailQuery.

```csharp
public IList<JmapMessageInfo> ListMessages(string folderId = null, MailQuery query = null, 
    int position = 0, int limit = 100, CancellationToken cancellationToken = default)
```

## Remarks

Position applies to the server query. Missing messages between query/get are skipped. The default order is receivedAt descending. Unsupported search operators are rejected.

### See Also

* class [JmapMessageInfo](../../jmapmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [JmapClient](../)
* namespace [Aspose.Email.Clients.Jmap](../../jmapclient/)
* assembly [Aspose.Email](../../../)


