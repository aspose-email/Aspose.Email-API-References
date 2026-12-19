---
title: "Aspose::Email::Mapi::MapiRecipientCollection::Add метод"
linktitle: "Добавить"
articleTitle: "Добавить"
second_title: "Aspose.Email for C++"
description: "Добавляет объект в конец T:System::Collections::ObjectModel::Collection`1 ."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapirecipientcollection/add/
---

## Add (1 of 4) {#add_1}

Добавляет объект в конец T:System::Collections::ObjectModel::Collection`1 .

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(const System::SharedPtr < MapiRecipient > & item)
```

| Параметр | Описание |
| --- | --- |
| item | Объект, который будет добавлен в конец T:System::Collections::ObjectModel::Collection`1 . Значение может быть null для ссылочных типов. |

---

## Add (2 of 4) {#add_2}

Добавляет нового получателя.

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String address, System::String addressType, System::String displayName, MapiRecipientType recipientType)
```

| Параметр | Описание |
| --- | --- |
| адрес | Почтовый адрес получателя. |
| addressType | Тип адреса. |
| displayName | Отображаемое имя получателя. |
| recipientType | Тип получателя. |

---

## Add (3 of 4) {#add_3}

Добавляет нового получателя.

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String address, System::String addressType, System::String displayName, MapiRecipientType recipientType, bool updateDisplayNames)
```

| Параметр | Описание |
| --- | --- |
| адрес | Почтовый адрес получателя. |
| addressType | Тип адреса. |
| displayName | Отображаемое имя получателя. |
| recipientType | Тип получателя. |
| updateDisplayNames | Отображаемые имена будут обновлены, если значение истинно. |

---

## Add (4 of 4) {#add_4}

Добавляет нового получателя.

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String address, System::String displayName, MapiRecipientType recipientType)
```

| Параметр | Описание |
| --- | --- |
| адрес | Почтовый адрес получателя. |
| displayName | Отображаемое имя получателя. |
| recipientType | Тип получателя. |

