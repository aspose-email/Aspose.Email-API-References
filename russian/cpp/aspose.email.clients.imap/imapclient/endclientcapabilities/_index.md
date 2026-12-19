---
title: "Aspose::Email::Clients::Imap::ImapClient::EndClientCapabilities метод"
linktitle: "EndClientCapabilities"
articleTitle: "EndClientCapabilities"
second_title: "Aspose.Email for C++"
description: "Ожидает завершения ожидающей асинхронной операции."
type: docs
weight: 680
url: /ru/cpp/aspose.email.clients.imap/imapclient/endclientcapabilities/
---

## EndClientCapabilities {#endclientcapabilities}

Ожидает завершения ожидающей асинхронной операции. Обратите внимание, эта операция работает только если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161

**Returns:** Returns array with capabilities which are supported by a server.

```cpp
EndClientCapabilities(System::SharedPtr < System::IAsyncResult > asyncResult)
```

| Параметр | Описание |
| --- | --- |
| asyncResult | Ссылка на ожидающий асинхронный запрос, который необходимо дождаться. |

