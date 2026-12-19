---
title: "Aspose::Email::Clients::Imap::ImapQueryBuilder::HasHeader method"
linktitle: "HasHeader"
articleTitle: "HasHeader"
second_title: "Aspose.Email for C++"
description: "Ищите сообщения, у которых есть заголовок с указанным именем поля и который содержит указанную строку в тексте заголовка (то, что следует после двоеточия)."
type: docs
weight: 70
url: /ru/cpp/aspose.email.clients.imap/imapquerybuilder/hasheader/
---

## HasHeader {#hasheader}

Ищет сообщения, у которых есть заголовок с указанным именем поля и содержащий указанную строку в тексте заголовка (то, что следует после двоеточия). Если строка для поиска имеет нулевую длину, это соответствует всем сообщениям, у которых есть строка заголовка с указанным именем поля, независимо от содержимого.

**Returns:** MailQuery that represents search query (one searching criteria).

```cpp
HasHeader(System::String fieldName, System::String fieldValue)
```

| Параметр | Описание |
| --- | --- |
| fieldName | Имя поля. |
| fieldValue | Значение поля. |

