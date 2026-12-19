---
title: "Aspose::Email::PersonalInfo::VCard::VCardContact::LoadAsMultiple метод"
linktitle: "LoadAsMultiple"
articleTitle: "LoadAsMultiple"
second_title: "Aspose.Email for C++"
description: "Загружает список контактов из потока с несколькими контактами."
type: docs
weight: 150
url: /ru/cpp/aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/
---

## LoadAsMultiple (1 of 6) {#loadasmultiple_1}

Загружает список контактов из потока с несколькими контактами.

**Returns:** List of contacs

```cpp
LoadAsMultiple(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Исходный поток |

---

## LoadAsMultiple (2 of 6) {#loadasmultiple_2}

Загружает список контактов из потока с несколькими контактами.

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < System::Text::Encoding > encoding)
```

| Параметр | Описание |
| --- | --- |
| поток | Исходный поток |
| кодировка | Кодировка потока данных, если null, то будет использована UTF8. |

---

## LoadAsMultiple (3 of 6) {#loadasmultiple_3}

Загружает список контактов из потока с несколькими контактами.

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < VCardLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| поток | Исходный поток |
| options | Дополнительные параметры при загрузке VCardContact |

---

## LoadAsMultiple (4 of 6) {#loadasmultiple_4}

Загружает список контактов из файла с несколькими контактами.

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| filePath | Исходный файл |

---

## LoadAsMultiple (5 of 6) {#loadasmultiple_5}

Загружает список контактов из файла с несколькими контактами.

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::String filePath, System::SharedPtr < System::Text::Encoding > encoding)
```

| Параметр | Описание |
| --- | --- |
| filePath | Исходный файл |
| кодировка | Кодировка данных файла, если null, то будет использована UTF8. |

---

## LoadAsMultiple (6 of 6) {#loadasmultiple_6}

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::String filePath, System::SharedPtr < VCardLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| filePath | Исходный файл |
| options | Дополнительные параметры при загрузке VCardContact |

