---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader::EnumerateMessageInfo метод"
linktitle: "EnumerateMessageInfo"
articleTitle: "EnumerateMessageInfo"
second_title: "Aspose.Email for C++"
description: "Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище."
type: docs
weight: 60
url: /ru/cpp/aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/
---

## EnumerateMessageInfo (1 of 3) {#enumeratemessageinfo_1}

Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище.

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in storage.

```cpp
EnumerateMessageInfo()
```

---

## EnumerateMessageInfo (2 of 3) {#enumeratemessageinfo_2}

Перечисляет указанное количество записей информации о сообщениях, начиная с заданного индекса.

**Returns:** An enumerable collection of MboxMessageInfo instances starting from the specified index. The collection may be empty if there are no messages in the specified range.

```cpp
EnumerateMessageInfo(int32_t startIndex, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| startIndex | Нулевой индекс первого сообщения для получения. Если startIndex больше или равен общему количеству элементов, генерируется исключение ArgumentOutOfRangeException. |
| количество | Максимальное количество записей информации о сообщениях для получения. Если установлено значение -1, будут прочитаны все сообщения, начиная с начального индекса. |

---

## EnumerateMessageInfo (3 of 3) {#enumeratemessageinfo_3}

Перечисляет информацию о сообщениях, соответствующую указанному запросу.

**Returns:** An enumerable collection of MboxMessageInfo instances that match the specified query. The collection may be empty if no messages match.

```cpp
EnumerateMessageInfo(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, используемый для фильтрации сообщений. |

