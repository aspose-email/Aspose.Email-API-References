---
title: "Aspose::Email::Clients::Graph::IGraphClient::CreateOrUpdateOverride метод"
linktitle: "CreateOrUpdateOverride"
articleTitle: "CreateOrUpdateOverride"
second_title: "Aspose.Email for C++"
description: "Создать переопределение для отправителя, идентифицированного SMTP-адресом."
type: docs
weight: 110
url: /ru/cpp/aspose.email.clients.graph/igraphclient/createorupdateoverride/
---

## CreateOrUpdateOverride (1 of 2) {#createorupdateoverride_1}

Создать переопределение для отправителя, идентифицированного SMTP-адресом. Будущие сообщения от этого SMTP-адреса будут постоянно классифицироваться согласно указанному переопределению. Примечание:

**Returns:** virtual System::SharedPtr < ClassificationOverride > Aspose::Email::Clients::Graph::

```cpp
CreateOrUpdateOverride(System::SharedPtr < ClassificationOverride > classificationOverride)
```

| Параметр | Описание |
| --- | --- |
| classificationOverride |  |

---

## CreateOrUpdateOverride (2 of 2) {#createorupdateoverride_2}

Создать переопределение для отправителя, идентифицированного SMTP-адресом. Будущие сообщения от этого SMTP-адреса будут постоянно классифицироваться согласно указанному переопределению. Примечание:

**Returns:** virtual System::SharedPtr < ClassificationOverride > Aspose::Email::Clients::Graph::

```cpp
CreateOrUpdateOverride(System::SharedPtr < MailAddress > sender, ClassificationType classifyAs)
```

| Параметр | Описание |
| --- | --- |
| отправитель | Информация об адресе электронной почты отправителя, для которого создаётся переопределение. |
| classifyAs | Значение, которое указывает, как входящие сообщения от конкретного отправителя всегда должны классифицироваться. |

