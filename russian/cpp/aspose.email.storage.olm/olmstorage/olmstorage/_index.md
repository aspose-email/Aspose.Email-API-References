---
title: "Aspose::Email::Storage::Olm::OlmStorage::OlmStorage конструктор"
linktitle: "OlmStorage"
articleTitle: "OlmStorage"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса OlmStorage."
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage.olm/olmstorage/olmstorage/
---

## OlmStorage (1 of 3) {#olmstorage_1}

Инициализирует новый экземпляр класса OlmStorage. Позволяет установить метод обратного вызова для обработки исключений, возникающих во время обхода хранилища OLM.

**Returns:** Aspose::Email::Storage::Olm::

```cpp
OlmStorage(Exceptions::TraversalExceptionsCallback callback)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Обратный вызов исключения. |

---

## OlmStorage (2 of 3) {#olmstorage_2}

Инициализирует новый экземпляр класса OlmStorage.

**Returns:** Returns an OlmStorage instance which is loaded from the specified file.

```cpp
OlmStorage(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла OLM. |

---

## OlmStorage (3 of 3) {#olmstorage_3}

Инициализирует новый экземпляр класса OlmStorage.

**Returns:** Returns an OlmStorage instance which is loaded from the specified stream.

```cpp
OlmStorage(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Исходный поток System::IO::Stream с данными хранилища OLM. |

