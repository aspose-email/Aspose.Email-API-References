---
title: "Aspose::Email::Storage::Olm::OlmStorage::Load метод"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "Загрузить хранилище OLM из потока."
type: docs
weight: 110
url: /ru/cpp/aspose.email.storage.olm/olmstorage/load/
---

## Load (1 of 2) {#load_1}

Загружает хранилище OLM из потока. Этот метод используется, когда объект OlmStorage создаётся с помощью конструктора, принимающего параметр TraversalExceptionsCallback.

**Returns:** 'true' if the file has been loaded successfully and further traversal is possible; otherwise, false.

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток. |

---

## Load (2 of 2) {#load_2}

Загрузить хранилище OLM из файла. Этот метод используется, когда объект OlmStorage создаётся с помощью конструктора с параметром TraversalExceptionsCallback.

**Returns:** 'true' if the file has been loaded successfully and further traversal is possible; otherwise, false.

```cpp
Load(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла. |

