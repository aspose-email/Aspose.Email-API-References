---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::Restore method"
linktitle: "Restore"
articleTitle: "Restore"
second_title: "Aspose.Email for C++"
description: "Восстанавливает папки Exchange из указанного личного хранилища."
type: docs
weight: 400
url: /ru/cpp/aspose.email.clients.exchange.dav/exchangeclient/restore/
---

## Restore (1 of 6) {#restore_1}

Восстанавливает папки Exchange из указанного личного хранилища.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < Storage::Pst::PersonalStorage > pst, Storage::Pst::RestoreOptions options)
```

| Параметр | Описание |
| --- | --- |
| pst | Личное хранилище, содержащее резервные копии папок imap. |
| options | Параметры восстановления. |

---

## Restore (2 of 6) {#restore_2}

Восстанавливает указанные папки Exchange из заданного личного хранилища.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < Storage::Pst::PersonalStorage > pst, System::SharedPtr < ExchangeFolderInfoCollection > folders, Storage::Pst::RestoreOptions options)
```

| Параметр | Описание |
| --- | --- |
| pst | Личное хранилище, содержащее резервные копии папок Exchange. |
| папки | Папки, которые нужно восстановить. |
| options | Параметры восстановления. |

---

## Restore (3 of 6) {#restore_3}

Восстанавливает папки Exchange из указанного личного хранилища.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < System::IO::Stream > stream, Storage::Pst::RestoreOptions options)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, содержащий личное хранилище. |
| options | Параметры восстановления. |

---

## Restore (4 of 6) {#restore_4}

Восстанавливает указанные папки Exchange из заданного личного хранилища.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < ExchangeFolderInfoCollection > folders, Storage::Pst::RestoreOptions options)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, содержащий личное хранилище. |
| папки | Папки, которые нужно восстановить. |
| options | Параметры восстановления. |

---

## Restore (5 of 6) {#restore_5}

Восстанавливает папки Exchange из указанного файла личного хранилища.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::String fileName, Storage::Pst::RestoreOptions options)
```

| Параметр | Описание |
| --- | --- |
| fileName | Путь к файлу личного хранилища. |
| options | Параметры восстановления. |

---

## Restore (6 of 6) {#restore_6}

Восстанавливает указанные папки Exchange из указанного файла личного хранилища.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::String fileName, System::SharedPtr < ExchangeFolderInfoCollection > folders, Storage::Pst::RestoreOptions options)
```

| Параметр | Описание |
| --- | --- |
| fileName | Путь к файлу личного хранилища. |
| папки | Папки, которые нужно восстановить. |
| options | Параметры восстановления. |

