---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader::EnumerateMessages метод"
linktitle: "EnumerateMessages"
articleTitle: "EnumerateMessages"
second_title: "Aspose.Email for C++"
description: "Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище."
type: docs
weight: 70
url: /ru/cpp/aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/
---

## EnumerateMessages (1 of 6) {#enumeratemessages_1}

Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище.

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in storage.

```cpp
EnumerateMessages()
```

---

## EnumerateMessages (2 of 6) {#enumeratemessages_2}

Перечисляет указанное количество почтовых сообщений, начиная с заданного индекса.

**Returns:** An enumerable collection of MailMessage instances starting from the specified index. The collection may be empty if there are no messages in the specified range.

```cpp
EnumerateMessages(int32_t startIndex, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| startIndex | Нулевой индекс первого сообщения для получения. Если startIndex больше или равен общему количеству элементов, генерируется исключение ArgumentOutOfRangeException. |
| количество | Максимальное количество сообщений для получения. Если установить значение -1, будут прочитаны все сообщения, начиная с начального индекса. |

---

## EnumerateMessages (3 of 6) {#enumeratemessages_3}

Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище.

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in storage.

```cpp
EnumerateMessages(System::SharedPtr < EmlLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| options | Указывает EmlLoadOptions при чтении сообщения из хранилища Mbox. |

---

## EnumerateMessages (4 of 6) {#enumeratemessages_4}

Перечисляет указанное количество почтовых сообщений, начиная с заданного индекса, используя предоставленные параметры загрузки.

**Returns:** An enumerable collection of MailMessage instances starting from the specified index. The collection may be empty if there are no messages in the specified range.

```cpp
EnumerateMessages(System::SharedPtr < EmlLoadOptions > options, int32_t startIndex, int32_t count)
```

| Параметр | Описание |
| --- | --- |
| options | EmlLoadOptions, указывающие, как должны загружаться файлы EML. |
| startIndex | Нулевой индекс первого сообщения для получения. Если startIndex больше или равен общему количеству элементов, генерируется исключение ArgumentOutOfRangeException. |
| количество | Максимальное количество сообщений для получения. Если установить значение -1, будут прочитаны все сообщения, начиная с начального индекса. |

---

## EnumerateMessages (5 of 6) {#enumeratemessages_5}

Перечисляет почтовые сообщения, соответствующие указанному запросу, используя предоставленные параметры загрузки.

**Returns:** An enumerable collection of MailMessage instances that match the specified query. The collection may be empty if no messages match.

```cpp
EnumerateMessages(System::SharedPtr < EmlLoadOptions > options, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| options | EmlLoadOptions, указывающие, как следует читать EML. |
| запрос | MailQuery, используемый для фильтрации сообщений. |

---

## EnumerateMessages (6 of 6) {#enumeratemessages_6}

Перечисляет почтовые сообщения, соответствующие указанному запросу.

**Returns:** An enumerable collection of MailMessage instances that match the specified query. The collection may be empty if no messages match.

```cpp
EnumerateMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, используемый для фильтрации сообщений. |

