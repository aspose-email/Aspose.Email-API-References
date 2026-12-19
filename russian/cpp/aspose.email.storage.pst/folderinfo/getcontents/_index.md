---
title: "Aspose::Email::Storage::Pst::FolderInfo::GetContents метод"
linktitle: "GetContents"
articleTitle: "GetContents"
second_title: "Aspose.Email for C++"
description: "Получить коллекцию сообщений."
type: docs
weight: 290
url: /ru/cpp/aspose.email.storage.pst/folderinfo/getcontents/
---

## GetContents (1 of 6) {#getcontents_1}

Получить коллекцию сообщений.

**Returns:** Collection of MessageInfo .

```cpp
GetContents()
```

---

## GetContents (2 of 6) {#getcontents_2}

Получить коллекцию сообщений.

**Returns:** Collection of MessageInfo .

```cpp
GetContents(bool tryToReadCorruptedContents)
```

| Параметр | Описание |
| --- | --- |
| tryToReadCorruptedContents | Если значение этого параметра равно true, метод попытается прочитать содержимое, даже если файл повреждён. Это значение можно использовать, если метод GetContents() бросает исключение, связанное с повреждением файла. Если значение этого параметра равно false, метод работает так же, как метод GetContents() без параметров. |

---

## GetContents (3 of 6) {#getcontents_3}

Получает коллекцию сообщений.

**Returns:** Collection of MessageInfo .

```cpp
GetContents(int32_t startIndex, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| startIndex | Индекс начального сообщения. |
| количество | Количество сообщений, которые будут получены. |

---

## GetContents (4 of 6) {#getcontents_4}

Получить коллекцию сообщений.

**Returns:** Collection of MessageInfo .

```cpp
GetContents(MessageKind kind)
```

| Параметр | Описание |
| --- | --- |
| kind | Тип сообщения. |

---

## GetContents (5 of 6) {#getcontents_5}

Получить коллекцию сообщений.

**Returns:** Collection of MessageInfo .

```cpp
GetContents(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |

---

## GetContents (6 of 6) {#getcontents_6}

Получает коллекцию сообщений.

**Returns:** Collection of MessageInfo .

```cpp
GetContents(System::SharedPtr < Tools::Search::MailQuery > query, int32_t startIndex, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий запрос поиска. |
| startIndex | Индекс начального сообщения. |
| количество | Количество сообщений, которые будут получены. |

