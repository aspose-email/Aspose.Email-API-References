---
title: "Aspose::Email::Mapi::MapiContact::FromVCard метод"
linktitle: "FromVCard"
articleTitle: "FromVCard"
second_title: "Aspose.Email for C++"
description: "Читает MapiContact из указанного потока, содержащего vCard."
type: docs
weight: 20
url: /ru/cpp/aspose.email.mapi/mapicontact/fromvcard/
---

## FromVCard (1 of 6) {#fromvcard_1}

Считывает MapiContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для чтения |

---

## FromVCard (2 of 6) {#fromvcard_2}

Считывает MapiContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < Aspose::Email::PersonalInfo::VCard::VCardLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для чтения |
| options | Дополнительные параметры при загрузке VCardContact |

---

## FromVCard (3 of 6) {#fromvcard_3}

Считывает MapiContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < System::Text::Encoding > encoding)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для чтения |
| кодировка | Кодировка данных потока |

---

## FromVCard (4 of 6) {#fromvcard_4}

Читает MapiContact из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла для чтения |

---

## FromVCard (5 of 6) {#fromvcard_5}

Читает MapiContact из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::String filePath, System::SharedPtr < Aspose::Email::PersonalInfo::VCard::VCardLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла для чтения |
| options | Дополнительные параметры при загрузке VCardContact |

---

## FromVCard (6 of 6) {#fromvcard_6}

Читает MapiContact из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::String filePath, System::SharedPtr < System::Text::Encoding > encoding)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла для чтения |
| кодировка | Кодировка данных файла |

