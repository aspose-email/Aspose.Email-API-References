---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateItem метод"
linktitle: "CreateItem"
articleTitle: "CreateItem"
second_title: "Aspose.Email for C++"
description: "Создает данный элемент в папке элементов по умолчанию."
type: docs
weight: 180
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/createitem/
---

## CreateItem (1 of 2) {#createitem_1}

Создает данный элемент в папке элементов по умолчанию.

**Returns:** The item Uri

```cpp
CreateItem(System::SharedPtr < Mapi::MapiMessageItemBase > item)
```

| Параметр | Описание |
| --- | --- |
| item | Элемент для создания. |

---

## CreateItem (2 of 2) {#createitem_2}

Создаёт указанный элемент в указанной папке.

**Returns:** The item Uri

```cpp
CreateItem(System::String folderUri, System::SharedPtr < Mapi::MapiMessageItemBase > item)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки, в которой должен быть создан элемент. |
| item | Элемент для создания. |

