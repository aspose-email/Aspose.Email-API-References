---
title: "Aspose::Email::Clients::Graph::IGraphClient::CreateRule метод"
linktitle: "CreateRule"
articleTitle: "CreateRule"
second_title: "Aspose.Email for C++"
description: "Создать правило сообщения, указав набор условий и действий."
type: docs
weight: 120
url: /ru/cpp/aspose.email.clients.graph/igraphclient/createrule/
---

## CreateRule {#createrule}

Создать правило сообщения, указав набор условий и действий. Outlook выполняет эти действия, если входящее сообщение во входящие пользователя соответствует указанным условиям. Разрешения: Один из следующих разрешений требуется для вызова этого API. Чтобы узнать больше, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) MailboxSettings.ReadWrite Делегированные (личная учетная запись Microsoft) MailboxSettings.ReadWrite Приложение MailboxSettings.ReadWrite

**Returns:** Created rule

```cpp
CreateRule(System::SharedPtr < Exchange::InboxRule > rule)
```

| Параметр | Описание |
| --- | --- |
| rule | Правило для создания во входящих |

