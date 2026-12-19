---
title: "Aspose::Email::Storage::Pst::PersonalStorage::Create метод"
linktitle: "Создать"
articleTitle: "Создать"
second_title: "Aspose.Email for C++"
description: "Создаёт PST в потоке."
type: docs
weight: 60
url: /ru/cpp/aspose.email.storage.pst/personalstorage/create/
---

## Create (1 of 3) {#create_1}

Создаёт PST в потоке.

**Returns:** A PersonalStorage object that represents the new PST.

```cpp
Create(System::SharedPtr < System::IO::Stream > stream, FileFormatVersion version)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, в котором создаётся PST. |
| version | Версия файла PST. |

---

## Create (2 of 3) {#create_2}

Создаёт PST в потоке.

**Returns:** A PersonalStorage object that represents the new PST.

```cpp
Create(System::SharedPtr < System::IO::Stream > stream, FileFormatVersion version, bool leaveStreamOpen)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, в котором создаётся PST. |
| version | Версия файла PST. |
| leaveStreamOpen | Оставить поток открытым, когда PersonalStorage освобождается. |

---

## Create (3 of 3) {#create_3}

Создаёт новый файл PST с указанным именем файла.

**Returns:** A PersonalStorage object that represents the new PST.

```cpp
Create(System::String fileName, FileFormatVersion version)
```

| Параметр | Описание |
| --- | --- |
| fileName | Полное имя файла. |
| version | Версия файла PST. |

