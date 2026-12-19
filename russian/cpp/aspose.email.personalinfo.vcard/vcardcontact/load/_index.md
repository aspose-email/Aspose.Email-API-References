---
title: "Aspose::Email::PersonalInfo::VCard::VCardContact::Load метод"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "Читает VCardContact из указанного потока, содержащего vCard."
type: docs
weight: 140
url: /ru/cpp/aspose.email.personalinfo.vcard/vcardcontact/load/
---

## Load (1 of 6) {#load_1}

Читает VCardContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read VCardContact

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для чтения |

---

## Load (2 of 6) {#load_2}

Читает VCardContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read VCardContact

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < System::Text::Encoding > encoding)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для чтения |
| кодировка | Кодировка данных потока |

---

## Load (3 of 6) {#load_3}

Читает VCardContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read VCardContact

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < VCardLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для чтения |
| options | Дополнительные параметры при загрузке VCardContact |

---

## Load (4 of 6) {#load_4}

Читает VCardContact из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read VCardContact

```cpp
Load(System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла для чтения |

---

## Load (5 of 6) {#load_5}

Читает VCardContact из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read VCardContact

```cpp
Load(System::String filePath, System::SharedPtr < System::Text::Encoding > encoding)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла для чтения |
| кодировка | Кодировка файла |

---

## Load (6 of 6) {#load_6}

Читает VCardContact из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** List of contacts

```cpp
Load(System::String filePath, System::SharedPtr < VCardLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| filePath | Исходный файл |
| options | Дополнительные параметры при загрузке VCardContact |

