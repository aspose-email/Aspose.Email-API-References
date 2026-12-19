---
title: "Aspose::Email::Clients::Imap::ImapClient::EndCopyMessage метод"
linktitle: "EndCopyMessage"
articleTitle: "EndCopyMessage"
second_title: "Aspose.Email for C++"
description: "Ожидает завершения ожидающей асинхронной операции."
type: docs
weight: 700
url: /ru/cpp/aspose.email.clients.imap/imapclient/endcopymessage/
---

## EndCopyMessage {#endcopymessage}

Ожидает завершения ожидающей асинхронной операции.

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
EndCopyMessage(System::SharedPtr < System::IAsyncResult > asyncResult)
```

| Параметр | Описание |
| --- | --- |
| asyncResult | Ссылка на ожидающий асинхронный запрос, который необходимо дождаться. |

