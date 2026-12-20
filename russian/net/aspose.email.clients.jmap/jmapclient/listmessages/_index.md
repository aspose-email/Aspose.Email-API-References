---
title: "JmapClient.ListMessages"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод JmapClient. Выводит страницу метаданных сообщений, при необходимости отфильтрованных с помощью MailQuery"
type: docs
weight: 240
url: /ru/net/aspose.email.clients.jmap/jmapclient/listmessages/
---
## JmapClient.ListMessages method

Выводит страницу метаданных сообщений, при необходимости отфильтрованную с помощью MailQuery.

```csharp
public IList<JmapMessageInfo> ListMessages(string folderId = null, MailQuery query = null, 
    int position = 0, int limit = 100, CancellationToken cancellationToken = default)
```

## Замечания

Позиция применяется к запросу сервера. Пропущенные сообщения между query/get пропускаются. Порядок по умолчанию — receivedAt по убыванию. Неподдерживаемые операторы поиска отклоняются.

### См. также

* class [JmapMessageInfo](../../jmapmessageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [JmapClient](../)
* namespace [Aspose.Email.Clients.Jmap](../../jmapclient/)
* assembly [Aspose.Email](../../../)


