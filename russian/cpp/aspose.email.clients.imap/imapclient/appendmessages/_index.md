---
title: "Aspose::Email::Clients::Imap::ImapClient::AppendMessages метод"
linktitle: "AppendMessages"
articleTitle: "AppendMessages"
second_title: "Aspose.Email for C++"
description: "Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию."
type: docs
weight: 30
url: /ru/cpp/aspose.email.clients.imap/imapclient/appendmessages/
---

## AppendMessages (1 of 4) {#appendmessages_1}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| сообщения | Перечисление электронных сообщений для загрузки |

---

## AppendMessages (2 of 4) {#appendmessages_2}

Загружает почтовое сообщение в указанную папку

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |

---

## AppendMessages (3 of 4) {#appendmessages_3}

Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию.

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| сообщения | Перечисление электронных сообщений для загрузки |

---

## AppendMessages (4 of 4) {#appendmessages_4}

Загружает почтовое сообщение в указанную папку

**Returns:** An unique id of appended message

```cpp
AppendMessages(System::String folderName, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < MailMessage >>> messages)
```

| Параметр | Описание |
| --- | --- |
| folderName | Папка, которая получит почтовое сообщение |
| сообщения | Перечисление электронных сообщений для загрузки |

