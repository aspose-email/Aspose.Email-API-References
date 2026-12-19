---
title: "Aspose::Email::Clients::Imap::ImapClient::MoveMessage метод"
linktitle: "MoveMessage"
articleTitle: "MoveMessage"
second_title: "Aspose.Email for C++"
description: "Перемещает сообщение"
type: docs
weight: 1640
url: /ru/cpp/aspose.email.clients.imap/imapclient/movemessage/
---

## MoveMessage (1 of 8) {#movemessage_1}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(int32_t sequenceNumber, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessage (2 of 8) {#movemessage_2}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessage (3 of 8) {#movemessage_3}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessage (4 of 8) {#movemessage_4}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessage (5 of 8) {#movemessage_5}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessage (6 of 8) {#movemessage_6}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | uid сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

---

## MoveMessage (7 of 8) {#movemessage_7}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::String uniqueId, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |

---

## MoveMessage (8 of 8) {#movemessage_8}

Перемещает сообщение

**Returns:** System::String Aspose::Email::Clients::Imap::

```cpp
MoveMessage(System::String uniqueId, System::String folderName, bool commitDeletions)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | uid сообщения |
| folderName | Имя папки, в которую будет перемещено сообщение |
| commitDeletions | Указывает, следует ли фиксировать удаления. |

