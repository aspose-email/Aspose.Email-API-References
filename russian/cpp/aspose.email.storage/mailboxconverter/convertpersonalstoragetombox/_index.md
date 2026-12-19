---
title: "Aspose::Email::Storage::MailboxConverter::ConvertPersonalStorageToMbox метод"
linktitle: "ConvertPersonalStorageToMbox"
articleTitle: "ConvertPersonalStorageToMbox"
second_title: "Aspose.Email for C++"
description: "Преобразует PersonalStorage в формат mbox, используя указанный MboxStorageWriter."
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage/mailboxconverter/convertpersonalstoragetombox/
---

## ConvertPersonalStorageToMbox (1 of 2) {#convertpersonalstoragetombox_1}

Преобразует PersonalStorage в формат mbox, используя указанный MboxStorageWriter.

**Returns:** static void Aspose::Email::Storage::

```cpp
ConvertPersonalStorageToMbox(System::SharedPtr < Pst::PersonalStorage > personalStorage, System::SharedPtr < Mbox::MboxStorageWriter > mboxStorageWriter, MessageAcceptanceCallback acceptanceCallback)
```

| Параметр | Описание |
| --- | --- |
| personalStorage | Персональное хранилище. |
| mboxStorageWriter | Записыватель mbox‑хранилища. |
| acceptanceCallback | Обратный вызов подтверждения, может быть null. |

---

## ConvertPersonalStorageToMbox (2 of 2) {#convertpersonalstoragetombox_2}

Преобразует PersonalStorage в формат mbox, используя указанный путь.

**Returns:** static void Aspose::Email::Storage::

```cpp
ConvertPersonalStorageToMbox(System::SharedPtr < Pst::PersonalStorage > personalStorage, System::String storagePath, MessageAcceptanceCallback acceptanceCallback)
```

| Параметр | Описание |
| --- | --- |
| personalStorage | Персональное хранилище. |
| storagePath | Путь для сохранения структуры personalStorage. |
| acceptanceCallback | Обратный вызов подтверждения, может быть null. |

