---
title: "Aspose::Email::MailMessage::LoadMessageStructure метод"
linktitle: "LoadMessageStructure"
articleTitle: "LoadMessageStructure"
second_title: "Aspose.Email for C++"
description: "Загружает структуру сообщения и индексы частей тела поиска текста и html‑тела."
type: docs
weight: 710
url: /ru/cpp/aspose.email/mailmessage/loadmessagestructure/
---

## LoadMessageStructure {#loadmessagestructure}

Загружает структуру сообщения и индексы частей тела поиска текста и html‑тела.

**Returns:** void Aspose::Email::

```cpp
LoadMessageStructure(System::SharedPtr < Clients::Imap::Commands::BodyStructureMultiPart > bodyStructure, System::SharedPtr < Clients::Imap::Commands::BodyStructurePart > & textBodyPart, System::SharedPtr < Clients::Imap::Commands::BodyStructurePart > & htmlBodyPart)
```

| Параметр | Описание |
| --- | --- |
| bodyStructure | BodyStructureMultiPart, содержащий структуру сообщения |
| textBodyPart | Индекс найденного текстового тела |
| htmlBodyPart | Индекс найденного html тела |

