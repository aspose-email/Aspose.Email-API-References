---
title: "Aspose::Email::Clients::Imap::ImapClient::ListMessage метод"
linktitle: "ListMessage"
articleTitle: "ListMessage"
second_title: "Aspose.Email for C++"
description: "Получает информацию о сообщении."
type: docs
weight: 1580
url: /ru/cpp/aspose.email.clients.imap/imapclient/listmessage/
---

## ListMessage (1 of 8) {#listmessage_1}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |

---

## ListMessage (2 of 8) {#listmessage_2}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## ListMessage (3 of 8) {#listmessage_3}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |

---

## ListMessage (4 of 8) {#listmessage_4}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## ListMessage (5 of 8) {#listmessage_5}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |

---

## ListMessage (6 of 8) {#listmessage_6}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

---

## ListMessage (7 of 8) {#listmessage_7}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::String uniqueId)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |

---

## ListMessage (8 of 8) {#listmessage_8}

Получает информацию о сообщении.

**Returns:** Returns ImapMessageInfo objects

```cpp
ListMessage(System::String uniqueId, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageExtraFields)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| messageExtraFields | Список дополнительных параметров для сообщения, которые будут запрошены. |

