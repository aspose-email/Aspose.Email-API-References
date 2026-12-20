---
title: "JmapClient.Send"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод JmapClient. Импортирует и отправляет MailMessage с явно выбранной идентичностью и папкой черновиков"
type: docs
weight: 320
url: /ru/net/aspose.email.clients.jmap/jmapclient/send/
---
## JmapClient.Send method

Импортирует и отправляет MailMessage с явно выбранной идентичностью и папкой черновиков.

```csharp
public string Send(MailMessage message, string identityId, string draftsFolderId, 
    CancellationToken cancellationToken = default)
```

## Замечания

При ошибке отправки импортированный черновик сохраняется; JmapException.ObjectId содержит его идентификатор. Успех означает, что отправка была принята, а не то, что доставка завершена.

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [JmapClient](../)
* namespace [Aspose.Email.Clients.Jmap](../../jmapclient/)
* assembly [Aspose.Email](../../../)


