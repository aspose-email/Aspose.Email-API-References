---
title: "Aspose::Email::PersonalInfo::VCard::VCardContact::Save метод"
linktitle: "Сохранить"
articleTitle: "Сохранить"
second_title: "Aspose.Email for C++"
description: "Сохраняет этот MapiContact в указанный поток в формате vCard."
type: docs
weight: 160
url: /ru/cpp/aspose.email.personalinfo.vcard/vcardcontact/save/
---

## Save (1 of 6) {#save_1}

Сохраняет этот MapiContact в указанный поток в формате vCard. Поддерживаемая версия vCard — 2.1.

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для сохранения |

---

## Save (2 of 6) {#save_2}

Сохраняет этот MapiContact в указанный поток в формате, используя параметры по умолчанию. Поддерживаемый формат сохранения — vCard.

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream, Mapi::ContactSaveFormat saveFormat)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для сохранения |
| saveFormat | Формат сохранения |

---

## Save (3 of 6) {#save_3}

Сохраняет этот MapiContact в указанный поток, используя указанные параметры сохранения. Поддерживаемый параметр сохранения — VCardSaveOptions.

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < Mapi::ContactSaveOptions > saveOptions)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для сохранения |
| saveOptions | Параметры сохранения |

---

## Save (4 of 6) {#save_4}

Сохраняет этот MapiContact в файл vCard с параметрами по умолчанию. Поддерживаемая версия vCard — 2.1.

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла vCard |

---

## Save (5 of 6) {#save_5}

Сохраняет этот MapiContact в указанный файл в формате, используя параметры по умолчанию. Поддерживаемый формат сохранения — vCard.

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::String filePath, Mapi::ContactSaveFormat saveFormat)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла vCard |
| saveFormat | Формат сохранения |

---

## Save (6 of 6) {#save_6}

Сохраняет этот MapiContact в файл, используя указанные параметры сохранения. Поддерживаемый параметр сохранения — VCardSaveOptions.

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::String filePath, System::SharedPtr < Mapi::ContactSaveOptions > saveOptions)
```

| Параметр | Описание |
| --- | --- |
| filePath | Имя файла vCard |
| saveOptions | Параметры сохранения |

