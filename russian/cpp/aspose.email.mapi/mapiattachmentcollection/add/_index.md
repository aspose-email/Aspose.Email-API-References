---
title: "Aspose::Email::Mapi::MapiAttachmentCollection::Add метод"
linktitle: "Добавить"
articleTitle: "Добавить"
second_title: "Aspose.Email for C++"
description: "Добавляет объект в конец T:System::Collections::ObjectModel::Collection`1 ."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapiattachmentcollection/add/
---

## Add (1 of 5) {#add_1}

Добавляет объект в конец T:System::Collections::ObjectModel::Collection`1 .

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(const System::SharedPtr < MapiAttachment > & item)
```

| Параметр | Описание |
| --- | --- |
| item | Объект, который будет добавлен в конец T:System::Collections::ObjectModel::Collection`1 . Значение может быть null для ссылочных типов. |

---

## Add (2 of 5) {#add_2}

Добавляет новое вложение.

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::ArrayPtr< uint8_t > data)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя вложения. |
| данные | Данные вложения. |

---

## Add (3 of 5) {#add_3}

Добавляет новое вложение в виде встроенного сообщения.

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::SharedPtr < MapiMessage > msg)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя вложения. |
| msg | Объект MapiMessage, представляющий вложенное сообщение. |

---

## Add (4 of 5) {#add_4}

Добавляет ссылочное вложение в коллекцию, используя указанное имя и параметры конфигурации.

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::SharedPtr < ReferenceAttachmentOptions > options)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя вложения, отображаемое в сообщении. |
| options | Экземпляр ReferenceAttachmentOptions, содержащий детали конфигурации ссылочного вложения, такие как общая ссылка, URL и имя поставщика. |

---

## Add (5 of 5) {#add_5}

Добавляет ссылочное вложение.

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::String sharedLink, System::String url, System::String providerName)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя вложения. |
| sharedLink | Полностью квалифицированная общая ссылка на вложение, предоставленная веб‑службой, управляющей вложением. |
| url | Расположение файла. |
| providerName | Имя поставщика ссылочного вложения. |

