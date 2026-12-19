---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateTask метод"
linktitle: "CreateTask"
articleTitle: "CreateTask"
second_title: "Aspose.Email for C++"
description: "Создает данную задачу в папке задач по умолчанию."
type: docs
weight: 210
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/createtask/
---

## CreateTask (1 of 2) {#createtask_1}

Создает данную задачу в папке задач по умолчанию.

**Returns:** A task uri

```cpp
CreateTask(System::SharedPtr < ExchangeTask > task)
```

| Параметр | Описание |
| --- | --- |
| задача | Задача для создания. |

---

## CreateTask (2 of 2) {#createtask_2}

Создаёт указанную задачу в заданной папке.

**Returns:** A task uri

```cpp
CreateTask(System::String folder, System::SharedPtr < ExchangeTask > task)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка, в которой должна быть создана задача. |
| задача | Задача для создания. |

