---
title: "Aspose::Email::Clients::Imap::ImapClient::CopyMessage метод"
linktitle: "CopyMessage"
articleTitle: "CopyMessage"
second_title: "Aspose.Email for C++"
description: "Копирует сообщение."
type: docs
weight: 560
url: /ru/cpp/aspose.email.clients.imap/imapclient/copymessage/
---

## CopyMessage (1 of 4) {#copymessage_1}

Копирует сообщение.

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(int32_t sequenceNumber, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет скопировано сообщение |

---

## CopyMessage (2 of 4) {#copymessage_2}

Копирует сообщение.

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет скопировано сообщение |

---

## CopyMessage (3 of 4) {#copymessage_3}

Копирует сообщение.

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| folderName | Имя папки, в которую будет скопировано сообщение |

---

## CopyMessage (4 of 4) {#copymessage_4}

Копирует сообщение.

**Returns:** If server supports UIDPLUS extension returns unique id of the copied message, otherwise returns null Please, read more https://tools.ietf.org/html/rfc4315

```cpp
CopyMessage(System::String uniqueId, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| folderName | Имя папки, в которую будет скопировано сообщение |

