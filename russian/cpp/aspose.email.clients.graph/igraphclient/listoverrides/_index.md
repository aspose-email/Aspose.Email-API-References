---
title: "Aspose::Email::Clients::Graph::IGraphClient::ListOverrides метод"
linktitle: "ListOverrides"
articleTitle: "ListOverrides"
second_title: "Aspose.Email for C++"
description: "Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом."
type: docs
weight: 470
url: /ru/cpp/aspose.email.clients.graph/igraphclient/listoverrides/
---

## ListOverrides {#listoverrides}

Получить переопределения, которые пользователь настроил для постоянной классификации сообщений от определённых отправителей определённым образом. Каждое переопределение соответствует SMTP‑адресу отправителя. Изначально у пользователя нет переопределений. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учётная запись работы или учебы) Mail.Read Делегированные (личная учётная запись Microsoft) Mail.Read Приложение Mail.Read

**Returns:** virtual System::SharedPtr <System::Collections::Generic::ListExt< System::SharedPtr < ClassificationOverride > > > Aspose::Email::Clients::Graph::

```cpp
ListOverrides(System::SharedPtr < ODataQueryBuilder > queryBuilder)
```

| Параметр | Описание |
| --- | --- |
| queryBuilder | Необязательный построитель запросов OData для фильтрации переопределений. |

