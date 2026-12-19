---
title: "Aspose::Email::Clients::Imap::Models::ImapMessageSet< T >::SetMessages метод"
linktitle: "SetMessages"
articleTitle: "SetMessages"
second_title: "Aspose.Email for C++"
description: "Установить диапазон номеров последовательности сообщений."
type: docs
weight: 60
url: /ru/cpp/aspose.email.clients.imap.models/imapmessageset/setmessages/
---

## SetMessages (1 of 5) {#setmessages_1}

Установить диапазон номеров последовательности сообщений.

```cpp
SetMessages(int32_t startSequenceNumber, int32_t endSequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| startSequenceNumber |  |
| endSequenceNumber |  |

---

## SetMessages (2 of 5) {#setmessages_2}

Установить номера последовательности сообщений.

```cpp
SetMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumbers)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumbers |  |

---

## SetMessages (3 of 5) {#setmessages_3}

Установить уникальные идентификаторы сообщений.

```cpp
SetMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < ImapMessageInfo >>> messageInfos)
```

| Параметр | Описание |
| --- | --- |
| messageInfos |  |

---

## SetMessages (4 of 5) {#setmessages_4}

Установить уникальные идентификаторы сообщений.

```cpp
SetMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIds)
```

| Параметр | Описание |
| --- | --- |
| uniqueIds |  |

---

## SetMessages (5 of 5) {#setmessages_5}

Установить диапазон уникальных идентификаторов сообщений.

```cpp
SetMessages(System::String startUniqueId, System::String endUniqueId)
```

| Параметр | Описание |
| --- | --- |
| startUniqueId |  |
| endUniqueId |  |

