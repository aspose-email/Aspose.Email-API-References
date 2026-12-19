---
title: "Aspose::Email::Clients::Graph::IGraphClient::CopyNotebook метод"
linktitle: "CopyNotebook"
articleTitle: "CopyNotebook"
second_title: "Aspose.Email for C++"
description: "Копирует блокнот в папку Notebooks в целевой библиотеке Documents."
type: docs
weight: 30
url: /ru/cpp/aspose.email.clients.graph/igraphclient/copynotebook/
---

## CopyNotebook {#copynotebook}

Копирует блокнот в папку Notebooks в целевой библиотеке Documents. Папка будет создана, если её нет. Для операций копирования следует асинхронный шаблон вызова: сначала вызывается действие Copy, затем опрашивается конечная точка операции для получения результата. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (рабочая или учебная учётная запись) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All; Делегированные (личная учётная запись Microsoft) Notes.Create, Notes.ReadWrite; Приложение Notes.ReadWrite.All.

**Returns:** If successful, this method returns an Operation-Location string. You may use this value to get the status of the operation.

```cpp
CopyNotebook(System::String itemId, System::String groupId, System::String renameAs)
```

| Параметр | Описание |
| --- | --- |
| itemId | Идентификатор элемента для копирования |
| groupId | Идентификатор группы, в которую копировать. Используйте только при копировании в группу Office 365. |
| renameAs | Имя копии. По умолчанию используется имя существующего элемента. |

