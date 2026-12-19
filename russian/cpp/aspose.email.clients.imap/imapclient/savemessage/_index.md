---
title: "Aspose::Email::Clients::Imap::ImapClient::SaveMessage метод"
linktitle: "SaveMessage"
articleTitle: "SaveMessage"
second_title: "Aspose.Email for C++"
description: "Скачивает сообщение с указанным порядковым номером и записывает его данные в предоставленный поток."
type: docs
weight: 1730
url: /ru/cpp/aspose.email.clients.imap/imapclient/savemessage/
---

## SaveMessage (1 of 8) {#savemessage_1}

Скачивает сообщение с указанным порядковым номером и записывает его данные в предоставленный поток.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |

---

## SaveMessage (2 of 8) {#savemessage_2}

Загружает сообщение с указанным порядковым номером и записывает его данные в локальный файл

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(int32_t sequenceNumber, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

---

## SaveMessage (3 of 8) {#savemessage_3}

Скачивает сообщение с указанным порядковым номером и записывает его данные в предоставленный поток.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| resultStream | Поток, который получит сообщение |

---

## SaveMessage (4 of 8) {#savemessage_4}

Загружает сообщение с указанным порядковым номером и записывает его данные в локальный файл

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

---

## SaveMessage (5 of 8) {#savemessage_5}

Скачивает сообщение с указанным порядковым номером и записывает его данные в предоставленный поток.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |

---

## SaveMessage (6 of 8) {#savemessage_6}

Загружает сообщение с указанным порядковым номером и записывает его данные в локальный файл

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

---

## SaveMessage (7 of 8) {#savemessage_7}

Скачивает сообщение с указанным порядковым номером и записывает его данные в предоставленный поток.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| resultStream | Поток, который получит сообщение |

---

## SaveMessage (8 of 8) {#savemessage_8}

Загружает сообщение с указанным порядковым номером и записывает его данные в локальный файл

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
SaveMessage(System::String uniqueId, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Путь к локальному файлу. Это не может быть каталогом |

