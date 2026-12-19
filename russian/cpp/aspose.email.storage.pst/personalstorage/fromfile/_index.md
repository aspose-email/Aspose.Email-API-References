---
title: "Aspose::Email::Storage::Pst::PersonalStorage::FromFile метод"
linktitle: "FromFile"
articleTitle: "FromFile"
second_title: "Aspose.Email for C++"
description: "Загрузить PST из файла."
type: docs
weight: 190
url: /ru/cpp/aspose.email.storage.pst/personalstorage/fromfile/
---

## FromFile (1 of 3) {#fromfile_1}

Загрузить PST из файла.

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromFile(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла .pst. |

---

## FromFile (2 of 3) {#fromfile_2}

Загрузить PST из файла.

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromFile(System::String fileName, bool writable)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла .pst. |
| записываемый | Если установить значение true, то файл pst будет поддерживать запись, иначе он будет открыт в режиме только для чтения. |

---

## FromFile (3 of 3) {#fromfile_3}

Загрузить PST из файла.

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromFile(System::String fileName, System::SharedPtr < PersonalStorageLoadOptions > loadOptions)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла .pst. |
| loadOptions | Параметры загрузки. |

