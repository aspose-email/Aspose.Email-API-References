---
title: "Aspose::Email::Storage::Pst::FolderInfo::EnumerateMessages method"
linktitle: "EnumerateMessages"
articleTitle: "EnumerateMessages"
second_title: "Aspose.Email for C++"
description: "Получает объекты MessageInfo из папки."
type: docs
weight: 160
url: /ru/cpp/aspose.email.storage.pst/folderinfo/enumeratemessages/
---

## EnumerateMessages (1 of 4) {#enumeratemessages_1}

Получает объекты MessageInfo из папки.

**Returns:** An enumerable collection of all MessageInfo objects in the folder, excluding folder associated information (FAI) items.

```cpp
EnumerateMessages()
```

---

## EnumerateMessages (2 of 4) {#enumeratemessages_2}

Получает коллекцию объектов MessageInfo, начиная с определённого индекса и ограниченную заданным количеством.

**Returns:** An enumerable collection of MessageInfo objects starting at the specified index.

```cpp
EnumerateMessages(int32_t startIndex, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| startIndex | Нулевой индекс первого сообщения для получения. |
| количество | Максимальное количество сообщений для получения. Если установлено -1, возвращаются все сообщения, начиная с указанного startIndex. |

---

## EnumerateMessages (3 of 4) {#enumeratemessages_3}

Получает коллекцию объектов MessageInfo указанного типа.

**Returns:** An enumerable collection of MessageInfo objects of the specified kind.

```cpp
EnumerateMessages(MessageKind kind)
```

| Параметр | Описание |
| --- | --- |
| kind | Тип элементов для получения, например обычные сообщения или элементы информации, связанные с папкой. |

---

## EnumerateMessages (4 of 4) {#enumeratemessages_4}

Получает коллекцию объектов MessageInfo, соответствующих указанному запросу.

**Returns:** An enumerable collection of MessageInfo objects matching the query.

```cpp
EnumerateMessages(System::SharedPtr < Tools::Search::MailQuery > mailQuery)
```

| Параметр | Описание |
| --- | --- |
| mailQuery | Критерии запроса, используемые для фильтрации сообщений. |

